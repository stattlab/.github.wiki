The size of a linear polymer chain can be characterized by the mean-square end-to-end distance. However, in cases of branched polymers, star polymers, ring polymers and other polymer architectures that are not linear, this quantity cannot be clearly defined, because they either have multipl eends or no ends at all.
That is why the size of most polymers can be characterized by the Radius of Gyration.
The square radius of gyration is defined as the average square distance between monomers in a given conformation and the polymer's centre of mass.
 
![Equation](https://latex.codecogs.com/png.latex?R_g^2%20%3D%20%5Cfrac%7B1%7D%7BN%7D%20%5Csum_%7Bi%3D1%7D%5E%7BN%7D%20%5Cleft(%20%5Cvec%7BR%7D_i%20-%20%5Cvec%7BR%7D_%7B%5Ctext%7Bcm%7D%7D%20%5Cright)%5E2.)


***


Generic Model Script for Radius of Gyration calculation​

The following block of code contains a generic Python script for processing GSD files. The script calculates the per-frame average radius of gyration squared for polymers identified from bond connectivity. It then plots the evolution of over simulation time and writes the per-frame data to a text file.

Below is the full code with inline comments and additional explanation after the code.

***

```
#!/usr/bin/env python3
import os
import sys
import numpy as np
import gsd
from gsd.fl import GSDFile
import gsd.hoomd
import matplotlib.pyplot as plt
from collections import defaultdict

def connected_components(bond_list):
    # Group connected particles based on bond connectivity.
    # Each entry in bond_list is (i, j), representing a bond between particles i and j.
    # This function returns a list of polymer "chains" (lists of particle indices).
    neighbors = defaultdict(set)
    for (i, j) in bond_list:
        neighbors[i].add(j)
        neighbors[j].add(i)
    visited = set()
    def component(start):
        stack = [start]
        chain = []
        while stack:
            node = stack.pop()
            if node not in visited:
                visited.add(node)
                chain.append(node)
                stack.extend(neighbors[node] - visited)
        return sorted(chain)
    polys = []
    for particle_idx in neighbors.keys():
        if particle_idx not in visited:
            polys.append(component(particle_idx))
    return polys

def process_gsd_file(file_path, dt=0.01, skip_time=40000):
    # file_path    : the GSD file to read.
    # dt           : simulation time step in tau units.
    # skip_time    : frames with time < skip_time are excluded.
    print(f"Processing: {file_path}")
    
    # Open the GSD file in read mode using the HOOMD schema.
    in_file = gsd.fl.GSDFile(
        name=file_path,
        mode='r',
        application="hoomd",
        schema="hoomd",
        schema_version=[1, 0]
    )
    trajectory = gsd.hoomd.HOOMDTrajectory(in_file)
    N_frames = in_file.nframes
    if N_frames == 0:
        print(f"Empty or invalid trajectory: {file_path}")
        in_file.close()
        return

    # Identify polymer chains using the first frame's bond information.
    bond_list = trajectory[0].bonds.group
    polymers = connected_components(bond_list)
    n_polymers = len(polymers)
    print(f"Number of polymers found = {n_polymers}")

    # Retrieve the box dimensions (assumed orthorhombic) to account for periodic boundaries.
    box_vec = trajectory[0].configuration.box[0:3]

    # Prepare lists to store per-frame time and computed Rg^2 values.
    times = []
    rg_sq_by_frame = []

    # Loop over each frame in the trajectory.
    for frame_idx in range(N_frames):
        frame = trajectory[frame_idx]
        step = frame.configuration.step
        time = step * dt  # Calculate simulation time in tau units.
        if time < skip_time:
            continue

        # Calculate absolute positions of particles by accounting for periodic boundaries.
        positions = frame.particles.position + frame.particles.image * box_vec

        # Compute Rg^2 for each polymer in the current frame.
        rg_sq_this_frame = []
        for polymer in polymers:
            polymer_pos = positions[polymer]
            # Compute the center-of-mass (COM) for the polymer.
            com = np.mean(polymer_pos, axis=0)
            # Compute the squared distance of each particle from the COM.
            diff = polymer_pos - com
            rg_sq = np.mean(np.sum(diff**2, axis=1))
            rg_sq_this_frame.append(rg_sq)
        
        # Average the Rg^2 values over all polymers in the frame.
        frame_mean = np.mean(rg_sq_this_frame)
        rg_sq_by_frame.append(frame_mean)
        times.append(time)

    in_file.close()  # Finished reading the GSD file.

    # Check if any frames were processed.
    if len(times) == 0:
        print(f"No frames after skip_time={skip_time} in {file_path}. No plot or text will be saved.\n")
        return

    # --- Plot the per-frame Rg^2 values ---
    plt.figure()
    plt.plot(times, rg_sq_by_frame, 'o-', label=r"$\langle R_g^2 \rangle$ per frame")
    plt.xlabel("Time [tau]")
    plt.ylabel(r"$R_g^2$")
    plt.title(f"Radius of Gyration Squared vs. Time\n{os.path.basename(file_path)}")
    plt.legend()
    plt.tight_layout()
    
    # Save the plot in the same directory as the input file.
    folder = os.path.dirname(file_path)
    base_name = os.path.splitext(os.path.basename(file_path))[0]
    out_plot = os.path.join(folder, f"Rg_vs_time_{base_name}.png")
    plt.savefig(out_plot)
    print(f"Plot saved to: {out_plot}")
    plt.close()

    # --- Write the per-frame data to a text file ---
    out_text_file = os.path.join(folder, f"rg_values_{base_name}.txt")
    with open(out_text_file, "w") as f:
        f.write(f"# File: {file_path}\n")
        f.write(f"# skip_time = {skip_time}\n")
        f.write(f"# time[tau], Rg^2(avg)\n")
        for t_val, rg_val in zip(times, rg_sq_by_frame):
            f.write(f"{t_val:12.6f}  {rg_val:12.6f}\n")
    print(f"Data file saved to: {out_text_file}\n")

def main():
    # Usage:
    # python calculate_rg.py <file1.gsd> [<file2.gsd> ... up to 5]
    # Processes each GSD file and outputs a plot and data file.
    args = sys.argv[1:]
    if not args:
        print("Usage: python calculate_rg.py <file1.gsd> [<file2.gsd> ... up to 5 files]")
        return
    if len(args) > 5:
        print("WARNING: More than 5 files provided. Only processing the first 5.")
        args = args[:5]

    # Simulation parameters.
    dt = 0.01
    skip_time = 400000  # Exclude frames with time < skip_time.

    # Process each provided GSD file.
    for file_path in args:
        if not os.path.isfile(file_path):
            print(f"File not found: {file_path}")
            continue
        process_gsd_file(file_path, dt=dt, skip_time=skip_time)

if __name__ == "__main__":
    main()
```


***


**Polymer Identification:**
The connected_components function groups particles into polymer chains based on their bonds. It builds a connectivity graph and uses a depth-first search approach to identify all particles connected by bonds.

**Reading the Trajectory:**
The process_gsd_file function opens the GSD file and processes its trajectory frames. The first frame's bond data is used to identify the polymers, and the simulation box dimensions are used to correctly compute particle positions under periodic boundary conditions.
​
**Computation:**
For each frame (after a defined skip_time), the script calculates the center-of-mass (COM) of each polymer. It then computes the radius of gyration squared as the average squared distance of each particle in a polymer from the COM.

**Averaging Over Polymers:**
The  values computed for each polymer are averaged over all polymers in the frame. This yields a single $Rg^2$ value per frame that represents the overall polymer size at that simulation time.

**Visualization and Output:**
The evolution of Radius of Gyration over time is plotted and saved as an image file. Additionally, the per-frame data is written to a text file for further analysis, keeping the data output separate from the visualization.
