# Compute the Angle Distribution function
---

In this page, a simple calculation of the angle distribution function is described.
The scripts takes as arguments : 
- input : input file to analyze
- start frame : the first frame of the gsd file to be considered
- end frame : the last frame of the gsd file that we want to analyze

This way, one can include, or exclude, as many frames in the calculation, or take for example 1 single frame and analyze ( at the end of the simulation).

The calculation in steps has : 

1. The script reads particle positions and their “image” flags from each frame in the GSD trajectory.

2. Positions are “unwrapped” by adding the box size multiplied by the image counts to get continuous coordinates.

3. For every triplet of consecutive particles j, j+1, j+2, it computes two vectors v1 and v2 (to the middle particle).

4. The angle between v1 and v2 is computed and converted to degrees.

5. All angles from all frames are collected into one array and plotted as a histogram.

```python
#!/usr/bin/env python3
import argparse
import numpy as np
import gsd.hoomd
import matplotlib.pyplot as plt

def angle_between(v1, v2):
    norm1 = np.linalg.norm(v1)
    norm2 = np.linalg.norm(v2)
    dot_val = np.dot(v1 / norm1, v2 / norm2)
    return np.degrees(np.arccos(np.clip(dot_val, -1.0, 1.0)))

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("-i", "--input", required=True)
    parser.add_argument("-s", "--start_frame", type=int, default=0)
    parser.add_argument("-e", "--end_frame", type=int, default=-1)
    args = parser.parse_args()

    with gsd.hoomd.open(args.input, 'r') as traj:
        nframes = len(traj)
        end_frame = nframes - 1 if args.end_frame < 0 else args.end_frame

        #identify chain boundaries in the first frame
        first_frame = traj[0]
        bonds = first_frame.bonds.group  # shape (N_bonds, 2)

        # Sort bonds
        idx_sorted = np.lexsort((bonds[:,1], bonds[:,0]))
        bonds_sorted = bonds[idx_sorted]

        # Find breaks & new polymer starts
        if len(bonds_sorted) > 1:
            breaks = np.where(bonds_sorted[:-1,1] != bonds_sorted[1:,0])[0] + 1
            polymer_delimiters = bonds_sorted[breaks, 0]
        else:
            polymer_delimiters = np.array([])

        # chain_starts: [0] + delimiters + [N_total_particles]
        N_part = len(first_frame.particles.position)
        chain_starts = [0] + polymer_delimiters.tolist() + [N_part]

        all_angles = []
        for frame_idx in range(args.start_frame, end_frame + 1):
            frame = traj[frame_idx]
            box   = frame.configuration.box[:3] # cubic box case
            pos   = frame.particles.position
            img   = frame.particles.image
            pos_unwrapped = pos + img * box

            #Compute angles within each chain
            for i in range(len(chain_starts) - 1):
                start_idx = chain_starts[i]
                end_idx   = chain_starts[i+1]
                for j in range(start_idx, end_idx - 2):
                    v1 = pos_unwrapped[j]   - pos_unwrapped[j+1]
                    v2 = pos_unwrapped[j+2] - pos_unwrapped[j+1]
                    all_angles.append(angle_between(v1, v2))

    #plot histogram
    plt.hist(all_angles, bins=180, range=(0, 180), edgecolor='black')
    plt.xlabel("Angle (degrees)")
    plt.ylabel("Frequency")
    plt.title("Angle Distribution Histogram")
    plt.show()

if __name__ == "__main__":
    main()


```

