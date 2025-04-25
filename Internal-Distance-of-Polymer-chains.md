# Root-Mean-Square (RMS) Internal Distance of Polymer Chains
## 1. Overview

Compute and plot \(RMS(s)\) for all subchain separations \(s\) in one or many frames of a GSD trajectory. This helps you:

- **Characterize** chain conformation at different length scales  
- **Monitor** equilibration by comparing to ideal- or worm-like-chain theory  

---

## 2. Theory & Scaling

### 2.1 Definition

$$
\langle r^2(s)\rangle
= \frac{1}{N_{\mathrm{pairs}}(s)} \sum_{i=1}^{N-s} \bigl\lVert \mathbf r_{i+s} - \mathbf r_i\bigr\rVert^2
\,\quad
RMS(s) = \sqrt{\langle r^2(s)\rangle}.
$$

### 2.2 Ideal Chain

$$
RMS_{\mathrm{ideal}}(s) \=\ b\\sqrt{s}.
$$

### 2.3 Worm-Like Chain (WLC)

Let \(\ell = s\,b\). Then

$$
RMS_{\mathrm{WLC}}(s)
= \sqrt{\,2\\ell_p\\ell \-\ 2\\ell_p^2\bigl(1 - e^{-\ell/\ell_p}\bigr)\}.
$$

---

## 3 Workflow  

1. **Open** GSD file and select start/end frames (with optional stride)  
2. **Unwrap** positions via image flags and box vectors  
3. **Identify** chains by connected-component analysis of the bond list  
4. **Accumulate**  
   $R_2(s)=\sum_{i=1}^{N-s}\|\mathbf r_{i+s}-\mathbf r_i\|^2$, and record $N_{\mathrm{pairs}}(s)$ for each $s$.

5. **Compute**  
   $\langle r^2(s)\rangle = R_2(s)/N_{\mathrm{pairs}}(s)$,  $\mathrm{RMS}(s)=\sqrt{\langle r^2(s)\rangle}$,  
6. **Plot** per-frame curves, average, ideal-chain line, and optional WLC line  
7. **Save** figure to PNG  

---

## 4 Implementation  

```python
#!/usr/bin/env python3

import sys
import os
import numpy as np
import matplotlib.pyplot as plt
import gsd.hoomd
from collections import defaultdict

def connected_components(bond_list):
    neighbors = defaultdict(set)
    seen = set()
    for a, b in bond_list:
        neighbors[a].add(b)
        neighbors[b].add(a)
    def component(node):
        stack = [node]
        comp = set()
        while stack:
            n = stack.pop()
            if n not in comp:
                comp.add(n)
                stack.extend(neighbors[n] - comp)
        return comp
    for node in neighbors:
        if node not in seen:
            comp = component(node)
            seen |= comp
            yield sorted(comp)

def compute_rms_internal_distances(positions, images, box_vec, bond_list, bond_length):
    unwrapped = positions + images * box_vec
    unwrapped -= np.mean(unwrapped, axis=0)
    chains = list(connected_components(bond_list))
    sum_r2 = {}
    count = {}
    for chain in chains:
        coords = unwrapped[chain]
        n = len(coords)
        for s in range(1, n):
            for j in range(n - s):
                r = coords[j + s] - coords[j]
                sum_r2[s] = sum_r2.get(s, 0.0) + np.dot(r, r)
                count[s] = count.get(s, 0)   + 1
    if not sum_r2:
        return None, None, None, None, None
    max_s = max(sum_r2)
    s_arr = np.arange(1, max_s + 1)
    sum_arr = np.array([sum_r2.get(s, 0.0) for s in s_arr])
    cnt_arr = np.array([count.get(s, 0) for s in s_arr])
    avg_r2 = sum_arr / cnt_arr
    rms    = np.sqrt(avg_r2)
    rms_res = rms / bond_length
    return s_arr, sum_arr, cnt_arr, rms, rms_res

def wlc_rms(s, lp, b):
    ℓ = s * b
    return np.sqrt(2*lp*ℓ - 2*lp**2*(1 - np.exp(-ℓ/lp)))

def main():
    if len(sys.argv) < 4:
        print("usage: python script.py file.gsd start_frame end_frame "
              "[--colormap] [--average] [-stride N] [--wlc lp b]")
        sys.exit(1)

    gsd_file    = sys.argv[1]
    start_frame = int(sys.argv[2])
    end_frame   = int(sys.argv[3])
    use_cmap    = '--colormap' in sys.argv
    do_avg      = '--average'  in sys.argv
    stride      = 1
    if '-stride' in sys.argv:
        idx = sys.argv.index('-stride')
        stride = int(sys.argv[idx+1])

    bond_length = 0.5
    lp = b_wlc = None
    if '--wlc' in sys.argv:
        i = sys.argv.index('--wlc')
        lp, b_wlc = float(sys.argv[i+1]), float(sys.argv[i+2])

    with gsd.hoomd.open(gsd_file, 'r') as traj:
        if start_frame<0 or end_frame>=len(traj) or start_frame> end_frame:
            print("invalid frame range"); sys.exit(1)

        all_s, all_sum, all_cnt = [], [], []
        frames = range(start_frame, end_frame+1, stride)
        for f in frames:
            frame    = traj[f]
            pos, img = frame.particles.position, frame.particles.image
            box      = frame.configuration.box[:3]
            bonds    = frame.bonds.group.astype(int)
            s, s2, cnt, rms, rmsr = compute_rms_internal_distances(
                pos, img, box, bonds, bond_length)
            if s is None: continue
            all_s.append(s); all_sum.append(s2); all_cnt.append(cnt)

    if not all_s:
        print("no data in selected frames"); return

    plt.figure(figsize=(8,5))
    if use_cmap:
        cmap = plt.cm.get_cmap('viridis', len(all_s))
        for i, s in enumerate(all_s):
            rms = np.sqrt(all_sum[i]/all_cnt[i])
            plt.plot(s, rms, color=cmap(i), label=f'frame {frames[i]}')
    else:
        for i, s in enumerate(all_s):
            rms = np.sqrt(all_sum[i]/all_cnt[i])
            plt.plot(s, rms, label=f'frame {frames[i]}')

    if do_avg:
        agg_sum = {}; agg_cnt = {}
        for s_arr, s2, cnt in zip(all_s, all_sum, all_cnt):
            for s_i, s2_i, c_i in zip(s_arr, s2, cnt):
                agg_sum[s_i] = agg_sum.get(s_i,0)+s2_i
                agg_cnt[s_i] = agg_cnt.get(s_i,0)+c_i
        s_sorted = np.array(sorted(agg_sum))
        avg_rms = np.sqrt(np.array([agg_sum[s] for s in s_sorted]) /
                          np.array([agg_cnt[s] for s in s_sorted]))
        plt.plot(s_sorted, avg_rms, 'k--', lw=2, label='average')

    # ideal chain
    max_s = max(s.max() for s in all_s)
    s_th = np.arange(1, max_s+1)
    plt.plot(s_th, bond_length*np.sqrt(s_th), 'k:', label='ideal chain')

    # WLC if requested
    if lp and b_wlc:
        plt.plot(s_th, wlc_rms(s_th, lp, b_wlc),
                 'r-.', label=f'WLC lp={lp}, b={b_wlc}')

    plt.xlabel("subchain separation $s$")
    plt.ylabel("RMS distance")
    plt.title(f"RMSID frames {start_frame}–{end_frame}, stride {stride}")
    plt.legend(); plt.grid(True); plt.tight_layout()
    out = os.path.join(os.path.dirname(gsd_file) or ".",
                       f"rmsid_{start_frame}_{end_frame}_s{stride}.png")
    plt.savefig(out, dpi=150)
    plt.show()
    print(f"Plot saved to {out}")

if __name__=="__main__":
    main()
```

## 6. References
* Kremer, K.; Grest, G. S. J. Chem. Phys. 1990, 92, 5057.

* Rubinstein, M.; Colby, R. Polymer Physics; Oxford University Press, 2003.

* Auhl, R. et al. J. Chem. Phys. 2003, 119, 12718.
