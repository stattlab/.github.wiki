# Compute the Angle Distribution function
---

In this page, a simple calculation of the angle distribution function is described.
The scripts takes as arguments : 
- input : input file to analyze
- start frame : the first frame of the gsd file to be considered
- end frame : the last frame of the gsd file that we want to analyze

This way, one can include, or exclude, as many frames in the calculation, or take for example 1 single frame and analyze ( at the end of the simulation).

**Angle Definition** : **In this angle definition, 0° means the consecutive bond vectors are parallel and aligned, and 180° means they are reversed (back-folding).**

The calculation in steps has : 
1. **Read the GSD File**  
   - The script opens the GSD trajectory and determines the total number of frames.  
   - It reads the **bond data** in the first frame to identify where each polymer chain begins and ends.

2. **Identify Chains**  
   - It looks for breaks where the second index of one bond is not the first index of the next bond; these breaks indicate new polymers.  
   - The resulting chain boundaries are stored as a list of start/end indices for each linear chain.
   - This simplistic chain identification only works for linear chains so be careful, if used with branched polymers for example it will fail.

3. **Loop Over the Chosen Frames**  
   - For each frame from `start_frame` to `end_frame`, the script loads the wrapped particle positions and the image flags.  
   - It **unwraps** each position by adding the box size multiplied by the integer image count (assuming an orthorhombic box).

4. **Compute Angles**  
   - Within each chain, the script loops over triplets of **consecutive particles** \((j, j+1, j+2)\).  
   - It forms two vectors, each connecting the middle particle to one of its neighbors, and calculates the angle in degrees between these vectors.

5. **Accumulate and Plot**  
   - All angles (from all chains in all frames) are collected into a single list.  
   - Finally, the script plots a histogram.

```python

import argparse
import numpy as np
import gsd.hoomd
import matplotlib.pyplot as plt

def angle_between(v1, v2):
    norm1 = np.linalg.norm(v1)
    norm2 = np.linalg.norm(v2)
    if norm1 == 0 or norm2 == 0:
        return np.nan
    dot_val = np.dot(v1 / norm1, v2 / norm2)
    return np.degrees(np.arccos(np.clip(dot_val, -1.0, 1.0)))

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("-i", "--input", required=True)
    parser.add_argument("-s", "--start_frame", type=int, default=0)
    parser.add_argument("-e", "--end_frame",   type=int, default=-1)
    args = parser.parse_args()

    with gsd.hoomd.open(args.input, 'r') as traj:
        nframes    = len(traj)
        end_frame  = nframes - 1 if args.end_frame < 0 else args.end_frame

        # identify chain boundaries from bonds in the first frame
        first_frame = traj[0]
        bonds = first_frame.bonds.group
        idx_sorted    = np.lexsort((bonds[:,1], bonds[:,0]))
        bonds_sorted  = bonds[idx_sorted]
        if len(bonds_sorted) > 1:
            breaks  = np.where(bonds_sorted[:-1,1] != bonds_sorted[1:,0])[0] + 1
            delimiters = bonds_sorted[breaks, 0]
        else:
            delimiters = np.array([])

        N_part = len(first_frame.particles.position)
        chain_starts = [0] + delimiters.tolist() + [N_part]

        all_angles = []
        for frame_idx in range(args.start_frame, end_frame + 1):
            frame = traj[frame_idx]
            box   = frame.configuration.box[:3]
            pos   = frame.particles.position
            img   = frame.particles.image
            pos_unwrapped = pos + img * box

            # angles for each chain
            for i in range(len(chain_starts) - 1):
                start = chain_starts[i]
                stop  = chain_starts[i+1]
                for j in range(start, stop - 2):
                    # bond vectors in the forward backbone direction
                    v1 = pos_unwrapped[j+1] - pos_unwrapped[j]
                    v2 = pos_unwrapped[j+2] - pos_unwrapped[j+1]
                    all_angles.append(angle_between(v1, v2))

    plt.hist(all_angles, bins=180, range=(0, 180), edgecolor='black')
    plt.xlabel("Angle (degrees)")
    plt.ylabel("Frequency")
    plt.title("Angle‑distribution histogram")
    plt.tight_layout()
    plt.show()

if __name__ == "__main__":
    main()


```

For testing purposes, one can draw configurations of small chains fixes at different angles and validate the proper measurement.
One good idea is to test the angle script in linear, rigid rods and in hilbert curves. 
* With the first configuration, one would get a distribution function with a peak at 0 angle degrees.
* With the hilbert curves, one would get a distribution function with a peak at 90 degrees.
One could use alternative placement of chains at specified angles to validate that the measurement of the angle is correct.


![](https://github.com/tzortziskoul/images/blob/main/ap.png)
![](https://github.com/tzortziskoul/images/blob/main/ah.png)


There is also the alternative definition one could use for the angle distribution function.
The script below calculates and plots the distribution of the angles with the 2nd definition, smooths the function using a gaussian kernel and plots the distribution evolution with a colorbar, indicating the frame number with a different color.
**In this angle definition, 180° means the consecutive bond vectors are parallel and aligned, and 0° means they are reversed (back-folding).**

```python
#!/usr/bin/env python3
"""
Usage
-----
python adf_evolution.py -i traj.gsd
python adf_evolution.py -i traj.gsd --stride 5
"""
import argparse
import numpy as np
import gsd.hoomd
import matplotlib.pyplot as plt
from matplotlib import cm
from collections import defaultdict

def connected_components(lists):
    neighbors = defaultdict(set)
    seen = set()
    for each in lists:
        for item in each:
            neighbors[item].update(each)

    def component(node, neighbors=neighbors, seen=seen, see=seen.add):
        nodes = set([node])
        next_node = nodes.pop
        while nodes:
            node = next_node()
            see(node)
            nodes |= neighbors[node] - seen
            yield node

    for node in neighbors:
        if node not in seen:
            yield sorted(component(node))

# ──────────────────────────────────────────────────────────────────────────
def angle_between(v1, v2):
    """
    Returns the standard geometric angle (0° to 180°) between vectors v1 and v2.
    """
    norm1, norm2 = np.linalg.norm(v1), np.linalg.norm(v2)
    if norm1 == 0 or norm2 == 0:
        return np.nan
    cos_val = np.dot(v1 / norm1, v2 / norm2)
    return np.degrees(np.arccos(np.clip(cos_val, -1.0, 1.0)))

try:
    from scipy.stats import gaussian_kde
    HAVE_SCIPY = True
except ModuleNotFoundError:
    HAVE_SCIPY = False
    from math import ceil
    def gaussian_kernel(sigma):
        r = ceil(3*sigma)
        x = np.arange(-r, r+1)
        k = np.exp(-0.5*(x/sigma)**2)
        return k/k.sum()

def smooth_pdf(angles, bins, bw, sigma):
    grid = np.linspace(0, 180, bins)
    if HAVE_SCIPY:
        kde = gaussian_kde(angles, bw_method=bw)
        return grid, kde(grid)
    counts, edges = np.histogram(angles, bins=bins, range=(0,180), density=True)
    k = gaussian_kernel(sigma)
    smooth = np.convolve(counts, k, mode="same")
    centres = 0.5*(edges[1:]+edges[:-1])
    return centres, smooth

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("-i","--input", required=True)
    ap.add_argument("-s","--start_frame", type=int, default=0)
    ap.add_argument("-e","--end_frame",   type=int, default=-1)
    ap.add_argument("--stride", type=int, default=1)
    ap.add_argument("--bins",   type=int, default=360)
    ap.add_argument("--bw",     default="scott")
    ap.add_argument("--sigma",  type=float, default=2.0)
    ap.add_argument("--cmap",   default="turbo")
    ap.add_argument("--cb_label", default="Frame index")
    args = ap.parse_args()

    with gsd.hoomd.open(args.input) as traj:
        last_frame = len(traj) - 1 if args.end_frame < 0 else args.end_frame
        frames = list(range(args.start_frame, last_frame+1, args.stride))
        cmap   = cm.get_cmap(args.cmap, len(frames))

        total_angles = 0
        all_angles   = []

        fig, ax = plt.subplots(figsize=(6.4,4.8))

        for k, f in enumerate(frames):
            fr   = traj[f]
            box  = fr.configuration.box[:3]
            # unwrap the positions
            pos  = fr.particles.position + fr.particles.image * box

            frame_angles = []
            # identify each chain in the frame
            for chain in connected_components(fr.bonds.group):
                p = pos[chain]
                b = np.diff(p, axis=0)  

                for i in range(len(b) - 1):
                    u = -b[i]       
                    v =  b[i+1]    
                    ang = angle_between(u, v)
                    frame_angles.append(ang)

            total_angles += len(frame_angles)
            all_angles.extend(frame_angles)

            x, y = smooth_pdf(frame_angles, args.bins, args.bw, args.sigma)
            ax.plot(x, y, color=cmap(k), lw=1.2)

        avg_theta = np.nanmean(all_angles)
        avg_cos   = np.nanmean(np.cos(np.radians(all_angles)))

        ax.set_xlabel("Angle (°)")
        ax.set_ylabel("Probability density")
        ax.set_title("Smoothed angle‑distribution evolution")
        ax.set_xlim(0,180)
        fig.tight_layout()

        norm = plt.Normalize(vmin=frames[0], vmax=frames[-1])
        sm   = cm.ScalarMappable(cmap=cmap, norm=norm)
        sm.set_array([])
        cbar = fig.colorbar(sm, ax=ax, pad=0.03)
        cbar.set_label(args.cb_label)
        plt.show()

if __name__ == "__main__":
    main()



```

## Common pitfalls and limitations 
1. In the first script, a rather simplistic chain identification scheme is used - it is short but can identify only linear chains - this bond breaking identification line is simplistic and works very good for linear polymer chains but it fails when it has to treat for example, branched polymers.
If one wants to analyze branched or star polymers, it would be preferrable to adopt the connected components function in the script, which can identify chain connections better.

2. Both scripts assume an orthorombic (cubic) box. The script fails when it has to do with tilted boxes. In general, when one has to treat tilted boxes, the best practice would be to transform the box back to cubic and wrap particles in the box.

3. Images must be saved in the gsd file , in order for the script to calculate angles accurately. If the images are not stored, then the unwrapping fails, and the script will not work.

4. The script has not been tested for cases of dynamic bond breaking events.

5. Be careful in choosing which of the 2 angle definitions is chosen at every time

## References

- K. Kremer & G. S. Grest, *Dynamics of Entangled Linear Polymer Melts: A Molecular-Dynamics Simulation*, J. Chem. Phys. **92**, 5057–5086 (1990). 
- M. Rubinstein & R. H. Colby, *Polymer Physics*, Oxford University Press, New York (2003).
