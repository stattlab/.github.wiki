# Calculation of Bond Distribution Function

This page includes an example script to calculate the bond distribution function from a gsd file.
It takes 3 arguments : 
- input file : the gsd file to analyze
- start_frame : the first frame to include in the calculation
- last_frame : the last frame to include in the calculation

The calculation has the following steps : 

1. The script reads the GSD trajectory and unpacks particle positions into continuous coordinates by adding the box size times the “image” flags.

2. It retrieves the bonded particle pairs from the file and computes the distance between each bonded pair.

3. These distances are collected into a histogram, then normalized to create a probability distribution.

4. Additional normalization is done by dividing by the volume of spherical shells around each bin to account for geometry.

5. The resulting normalized bond distribution is averaged over all frames and then plotted as a histogram.



```python
#!/usr/bin/env python3

import argparse
import numpy as np
import gsd.hoomd
import matplotlib.pyplot as plt

def main():
    parser = argparse.ArgumentParser(description="Compute bond distribution function from GSD.")
    parser.add_argument("-i", "--input", required=True, help="Input GSD file")
    parser.add_argument("-s", "--start_frame", type=int, default=0, help="First frame to process")
    parser.add_argument("-e", "--end_frame",   type=int, default=-1, help="Last frame to process (-1 = last)")
    args = parser.parse_args()

    with gsd.hoomd.open(args.input, 'r') as traj:
        nframes = len(traj)
        end_frame = nframes - 1 if args.end_frame < 0 else args.end_frame
        bond_dist_avg_hist = []
        num_bins = 100

        for frame_idx in range(args.start_frame, end_frame + 1):
            frame = traj[frame_idx]
            box = frame.configuration.box
            Lx, Ly, Lz = box[:3]
            pos_wrapped = frame.particles.position
            img_flags   = frame.particles.image
            pos_unwrapped = pos_wrapped + img_flags * np.array([Lx, Ly, Lz])

            bonds = frame.bonds.group  # shape (Nbonds, 2)
            bond_vecs = pos_unwrapped[bonds[:,1]] - pos_unwrapped[bonds[:,0]]
            bond_distances = np.linalg.norm(bond_vecs, axis=1)

            bond_dist_hist, bin_edges = np.histogram(bond_distances, bins=num_bins)
            bond_dist_hist = bond_dist_hist / bond_dist_hist.sum()
            bin_centers = 0.5 * (bin_edges[:-1] + bin_edges[1:])

            # Shell volume normalization
            shell_vols = (4.0 * np.pi / 3.0) * (bin_edges[1:]**3 - bin_edges[:-1]**3)
            bond_dist_avg_hist.append(bond_dist_hist / shell_vols)

        bond_dist_avg_hist = np.array(bond_dist_avg_hist)
        bond_dist_avg_hist = np.mean(bond_dist_avg_hist, axis=0)

        # Plot as a histogram using bin_centers as "data" and bond_dist_avg_hist as weights
        plt.hist(bin_centers, bins=bin_edges, weights=bond_dist_avg_hist,
                 edgecolor='black', alpha=0.7, label="Bond Distribution")

        plt.xlabel("Distance")
        plt.ylabel("Frequency")
        plt.title("Bond Distribution Function")
        plt.legend()
        plt.tight_layout()
        plt.show()

if __name__ == "__main__":
    main()
```
