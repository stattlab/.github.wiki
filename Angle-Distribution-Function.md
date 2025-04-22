# Compute the Angle Distribution function
---

In this page, a simple calculation of the angle distribution function is described.
The scripts takes as arguments : 
- input : input file to analyze
- start frame : the first frame of the gsd file to be considered
- end frame : the last frame of the gsd file that we want to analyze

This way, one can include, or exclude, as many frames in the calculation, or take for example 1 single frame and analyze ( at the end of the simulation).

**Angle Definition** : In this angle definition, 0° means the consecutive bond vectors are parallel and aligned, and 180° means they are reversed (back-folding).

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
One good idea is to test the angle script in linear, rigid rods and in hilbert curves. With the first configuration, one would get 