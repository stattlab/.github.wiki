# Computing RMS Internal Distances in a Single Frame

This guide shows a **minimal** example of how to compute and plot the root mean square (RMS) internal distances for a linear polymer chain using **HOOMD GSD** data.

This metric is often used:
- to examine the internal structure of the chain at different length scales,  
- and to validate that a chain has reached equilibrium (by comparing to expected behavior or monitoring changes over time).

For a subchain separation \(s\), **all possible** pairs of monomers separated by \(s\) bonds are used in the calculation, ensuring maximum statistics.

---

```python
#!/usr/bin/env python3

"""
Minimal script to compute and plot RMS internal distances for linear chains
from a single frame of a GSD file.

It unwrapped positions (accounting for periodic images in a cubic or orthorhombic box)
and then calculates all subchain separation distances from s=1 up to s=(chain_length-1).
For each chain, for each s, all possible monomer pairs (i, i+s) are considered.
 
Usage:
    python script.py path/to/simulation.gsd chain_length frame_index
"""

import os
import sys
import numpy as np
import matplotlib.pyplot as plt
import gsd.hoomd

def compute_rms_internal_distances(positions, images, box_vec, chain_length, bond_length):
    """
    Compute the RMS internal distances for all subchain separations s in a single frame.

    Args:
        positions      (np.ndarray): (N, 3) raw positions
        images         (np.ndarray): (N, 3) image flags for periodic unwrapping
        box_vec        (np.ndarray): (3,) box lengths (assuming cubic/orthorhombic)
        chain_length         (int) : Number of monomers in each chain
        bond_length        (float) : Characteristic bond length (used for rescaling)
    
    Returns:
        s_values             (np.ndarray): subchain separations, 1..(chain_length-1)
        measured_rms         (np.ndarray): RMS distances for each s
        measured_rms_rescaled(np.ndarray): RMS distances / bond_length
    """

    # Unwrap positions
    unwrapped = positions + images * box_vec

    # (Optional) shift by system center-of-mass (COM) — doesn't affect internal distances
    com = np.mean(unwrapped, axis=0)
    unwrapped -= com

    n_total = len(unwrapped)
    n_chains = n_total // chain_length

    s_values = np.arange(1, chain_length)
    sum_r2 = np.zeros_like(s_values, dtype=float)
    count_r2 = np.zeros_like(s_values, dtype=float)

    # Loop through each chain
    for c in range(n_chains):
        start = c * chain_length
        end = start + chain_length
        chain_coords = unwrapped[start:end]

        # Accumulate subchain distances for each separation s
        for i, s in enumerate(s_values):
            # Use all valid pairs i, i+s
            for j in range(chain_length - s):
                r_vec = chain_coords[j+s] - chain_coords[j]
                sum_r2[i] += np.dot(r_vec, r_vec)
                count_r2[i] += 1

    avg_r2 = sum_r2 / count_r2
    measured_rms = np.sqrt(avg_r2)
    measured_rms_rescaled = measured_rms / bond_length

    return s_values, measured_rms, measured_rms_rescaled

def main():
    if len(sys.argv) < 4:
        print("Usage: python script.py path/to/simulation.gsd chain_length frame_index")
        sys.exit(1)
    
    gsd_file = sys.argv[1]
    chain_length = int(sys.argv[2])
    frame_index = int(sys.argv[3])
    
    # Set a default bond length for rescaling (modify as needed)
    bond_length = 0.5

    with gsd.hoomd.open(gsd_file, 'r') as traj:
        total_frames = len(traj)
        if frame_index >= total_frames:
            print(f"Error: Frame {frame_index} is out of range. File has {total_frames} frames.")
            sys.exit(1)
        frame = traj[frame_index]
        positions = frame.particles.position
        images = frame.particles.image
        box_vec = frame.configuration.box[:3]  # for cubic/orthorhombic

    # Compute measured RMS internal distances
    s_vals, meas_rms, meas_rms_rescaled = compute_rms_internal_distances(
        positions, images, box_vec, chain_length, bond_length
    )

    # Plot the results
    plt.figure(figsize=(8, 5))
    plt.plot(s_vals, meas_rms, 'bo-', label='RMS (normal)')
    plt.plot(s_vals, meas_rms_rescaled, 'go-', label='RMS (rescaled)')
    plt.xlabel("Subchain separation s (bonds)")
    plt.ylabel("RMS internal distance")
    plt.title(f"RMS Internal Distance (Frame {frame_index})")
    plt.legend()
    plt.tight_layout()

    # Save figure
    output_dir = os.path.dirname(gsd_file) or "."
    save_name = os.path.join(output_dir, f"rmsid_frame_{frame_index}.png")
    plt.savefig(save_name, dpi=150)
    plt.show()

    print(f"Plot saved to {save_name}")

if __name__ == "__main__":
    main()
```

---

## Additional Notes & References

Various studies explore polymer chain conformation and scaling behavior in both coarse-grained and atomistic simulations. For ideal (or near-ideal) chain scaling or theoretical arguments, see, for example:

- (https://linkinghub.elsevier.com/retrieve/pii/S0009261411015508)

- (https://onlinelibrary.wiley.com/doi/10.1002/mats.201500013)

- (https://pubs.aip.org/jcp/article/150/9/091101/76067)

These references give additional background on the theoretical and computational approaches used to analyze and interpret internal chain structure in polymer simulations.