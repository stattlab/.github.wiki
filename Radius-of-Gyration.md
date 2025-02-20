# Calculation of Rg and Rg^2 for a gsd file trajectory.
Steps : 
1) Pass the gsd file as an argument to the command line while running the script
2) Identify monomers of each chain using the function **connected components(groups)** from the first frame.
3) Loop over all frames, unwrap positions using the simulation box dimensions and its periodic image ( must be recorded during the simulation)
 to compute the squared radius of gyration


```python
#!/usr/bin/env python3
import argparse
import numpy as np
import gsd
from gsd.fl import GSDFile
import gsd.hoomd
from collections import defaultdict

def connected_components(groups):
    """
    Group connected particles together based on the bond connectivity.
    
    Procedure:
    - Build a dictionary where each particle is linked to its neighbors.
    - Traverse the graph to collect all connected particles into a single group.
    - Return a list of sorted connected component groups.
    """
    neighbors = defaultdict(set)
    for group in groups:
        for item in group:
            neighbors[item].update(group)

    def component(node, visited):
        nodes = {node}
        comp = set()
        while nodes:
            n = nodes.pop()
            if n not in visited:
                visited.add(n)
                comp.add(n)
                nodes |= neighbors[n] - visited
        return sorted(comp)

    visited = set()
    components = []
    for node in neighbors:
        if node not in visited:
            components.append(component(node, visited))
    return components

def main():
    parser = argparse.ArgumentParser(description="Calculate the radius of gyration from a GSD file.")
    parser.add_argument("filename", help="Path to the GSD file to analyze")
    args = parser.parse_args()

    # Open the GSD file
    with GSDFile(name=args.filename, mode='r', application="hoomd",
                 schema="hoomd", schema_version=[1, 0]) as in_file:
        trajectory = gsd.hoomd.HOOMDTrajectory(in_file)
        N_frames = in_file.nframes

        # Determine polymer connectivity from the first frame
        polymers = list(connected_components(trajectory[0].bonds.group))
        Box = trajectory[0].configuration.box[:3]

        Rg_sq_all = []

        # Loop over all frames to compute the squared radius of gyration
        for frame in trajectory:
            # Unwrap positions using the simulation box dimensions
            pos = frame.particles.position + frame.particles.image * Box
            for pol in polymers:
                # Calculate the center of mass for each polymer
                cm = np.mean(pos[pol], axis=0)
                # Compute displacement from the center of mass
                diff = pos[pol] - cm
                # Calculate the squared radius of gyration and store it
                rg_sq = np.mean(np.sum(diff**2, axis=1))
                Rg_sq_all.append(rg_sq)

        avg_Rg_sq = np.average(Rg_sq_all)
        print(f"File: {args.filename}")
        print(f"Average Rg² = {avg_Rg_sq:.3f}")
        print(f"Rg = {np.sqrt(avg_Rg_sq):.3f}")

if __name__ == "__main__":
    main()
```