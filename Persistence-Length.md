# Persistence Length Calculation
## 1 Definition  
The persistence length $\ell_p$ measures how quickly bond-vector correlations decay along a polymer contour. It is defined by the exponential decay  
$\langle\cos\theta(r)\rangle = \exp(-r/\ell_p)$,  
where  
- $r = s\,\bar b$ is the contour distance for a separation of $s$ bonds (and $\bar b$ is the mean bond length),  
- $\theta(r)$ is the angle between bond vectors separated by contour length $r$.

---

## 2 Workflow  

1. **Open** the GSD trajectory and select start/end frames.  
2. **Unwrap** particle positions via image flags and box vectors, then center the system.  
3. **Extract** chains by finding connected components in the bond list.  
4. **Accumulate** bond-vector autocorrelations:  
   - Compute bond vectors  
     $\mathbf u_i = (\mathbf r_{i+1}-\mathbf r_i)/\|\mathbf r_{i+1}-\mathbf r_i\|$.  
   - For each separation $s$, sum dot-products  
     $R_c(s)=\sum_i \mathbf u_i\cdot\mathbf u_{i+s}$  
     and count pairs $N_{\rm pairs}(s)$.  
5. **Average**  
   $\langle\cos\theta(s)\rangle = R_c(s)/N_{\rm pairs}(s)$,  
   compute contour distances $r=s\,\bar b$.  
6. **Fit** $\ln\langle\cos\theta(r)\rangle$ versus $r$ for $r\le r_{\max}$ to a straight line; slope $m$ gives $\ell_p = -1/m$.  
7. **Output**  
   - `pers_correlation.dat`: two columns `r<cosθ(r)>`.  
   - `pers_fit.png`: plot of correlation data and exponential fit.

## 3 Implementation  

```python
#!/usr/bin/env python3
"""
Compute the persistence length of polymer chains from a GSD trajectory,
using per‐particle image flags for unwrapping.

Usage:
    python persistence_length.py --traj your_traj.gsd --outprefix pers

Outputs:
    pers_correlation.dat  # two columns: r    <cosθ(r)>
    pers_fit.png          # plot of correlation + fit
"""

import argparse
from collections import defaultdict
import numpy as np
import matplotlib.pyplot as plt
import gsd.hoomd

def connected_components(bond_list):
    """Yield sorted lists of atom indices for each connected component."""
    neighbors = defaultdict(set)
    seen = set()
    for a, b in bond_list:
        neighbors[a].add(b)
        neighbors[b].add(a)
    def comp(start):
        stack, comp_nodes = [start], []
        while stack:
            node = stack.pop()
            if node in seen:
                continue
            seen.add(node)
            comp_nodes.append(node)
            stack.extend(neighbors[node] - seen)
        return sorted(comp_nodes)
    for node in neighbors:
        if node not in seen:
            yield comp(node)

def extract_chains(frame):
    """Extract chain index lists from a GSD frame."""
    bond_array = frame.bonds.group
    bond_list = [tuple(b) for b in bond_array]
    return list(connected_components(bond_list))

def main(args):
    traj = gsd.hoomd.open(name=args.traj, mode='r')
    first = traj[0]
    chains = extract_chains(first)
    max_sep = max(len(c) for c in chains) - 1

    corr_accum  = np.zeros(max_sep)
    count_accum = np.zeros(max_sep, dtype=int)
    bond_lengths = []

    for frame in traj[args.start_frame : args.end_frame]:
        pos    = frame.particles.position
        images = frame.particles.image
        box    = np.array(frame.configuration.box[:3])

        unwrapped = pos + images * box
        unwrapped -= unwrapped.mean(axis=0)

        for a, b in frame.bonds.group:
            vec = unwrapped[b] - unwrapped[a]
            bond_lengths.append(np.linalg.norm(vec))

        for chain in extract_chains(frame):
            idx    = chain
            coords = unwrapped[idx]
            Δ      = coords[1:] - coords[:-1]
            norms  = np.linalg.norm(Δ, axis=1)
            valid  = norms > 0
            us     = (Δ[valid].T / norms[valid]).T
            L      = len(us)
            for s in range(1, L):
                dots = np.einsum('ij,ij->i', us[:-s], us[s:])
                corr_accum[s-1]  += dots.sum()
                count_accum[s-1] += len(dots)

    corr   = corr_accum / count_accum
    mean_b = np.mean(bond_lengths)
    s_vals = np.arange(1, max_sep+1)
    r      = s_vals * mean_b

    r_max    = args.fit_bonds * mean_b
    fit_mask = (r <= r_max) & (corr > 0)
    slope, intercept = np.polyfit(r[fit_mask], np.log(corr[fit_mask]), 1)
    lp = -1.0 / slope
    print(f"Estimated persistence length: {lp:.3f}")

    outdat = np.vstack([r, corr]).T
    np.savetxt(f"{args.outprefix}_correlation.dat",
               outdat, header="r    <cosθ(r)>")

    plt.figure()
    plt.plot(r, corr, 'o', label='data')
    plt.plot(r, np.exp(intercept + slope * r), '--',
             label=f'exp fit (≤{args.fit_bonds} bonds): lp = {lp:.2f}')
    plt.xlabel('contour distance r')
    plt.ylabel(r'$\langle\cos\theta(r)\rangle$')
    plt.legend()
    plt.tight_layout()
    plt.savefig(f"{args.outprefix}_fit.png", dpi=300)
    plt.show()

if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument('--traj',        required=True,
                        help="input GSD trajectory")
    parser.add_argument('--outprefix',   default='pers',
                        help="prefix for output files")
    parser.add_argument('--start-frame', type=int, default=0,
                        help="first frame to analyze (inclusive)")
    parser.add_argument('--end-frame',   type=int, default=None,
                        help="last frame (exclusive); default all")
    parser.add_argument('--fit-bonds',   type=int, default=10,
                        help="number of bonds up to which to fit exp decay")
    args = parser.parse_args()
    main(args)
