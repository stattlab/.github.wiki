# Compute the Angle Distribution Function

In this page, we describe two ways to calculate the angle distribution function (ADF) in polymer or molecular chains. We then provide separate scripts for each definition—**interior angle** vs. **exterior (turning) angle**—and discuss how to set up test cases and avoid common pitfalls.

---

## 1. Angle Definitions

### 1.1 Interior Angle Definition
- **Meaning:** 180° indicates that consecutive bond vectors are parallel and aligned (straight chain).  
- 0° indicates that the chain folds back on itself (back-folding).  
- Often called the “bond angle” in chemistry.

### 1.2 Exterior (Turning) Angle Definition
- **Meaning:** 0° indicates that consecutive bond vectors are parallel and aligned (straight chain).  
- 180° indicates the chain has reversed or back-folded.  
- Sometimes referred to as the “turning angle” between consecutive bonds.

---

## 2. Scripts for the Interior Angle

*2 scripts for the Interior Angle calculation are provided here :*

**1. The first script plots the average distribution of angles over frames**

```python
#!/usr/bin/env python3
"""
This script computes the "internal" (bond) angle between consecutive bonds:
    u = -(p[i+1] - p[i])
    v =    p[i+2] - p[i+1]

A perfectly linear chain yields 180°.
We accumulate angles over the specified frames and plot a histogram.
"""
import argparse
import numpy as np
import gsd.hoomd
import matplotlib.pyplot as plt
from collections import defaultdict

def connected_components(bond_list):
    neighbors = defaultdict(set)
    seen = set()
    for bond in bond_list:
        a, b = bond
        neighbors[a].add(b)
        neighbors[b].add(a)

    def component(node, neighbors=neighbors, seen=seen, see=seen.add):
        nodes = {node}
        next_node = nodes.pop
        while nodes:
            node = next_node()
            see(node)
            nodes |= neighbors[node] - seen
            yield node

    for node in neighbors:
        if node not in seen:
            yield sorted(component(node))

def angle_between(v1, v2):
    norm1 = np.linalg.norm(v1)
    norm2 = np.linalg.norm(v2)
    if norm1 == 0 or norm2 == 0:
        return np.nan
    dot_val = np.dot(v1 / norm1, v2 / norm2)
    return np.degrees(np.arccos(np.clip(dot_val, -1.0, 1.0)))

def main():
    parser = argparse.ArgumentParser(description="Compute internal angles over all frames.")
    parser.add_argument("-i", "--input", required=True, help="Input GSD/HOOMD trajectory")
    parser.add_argument("-s", "--start_frame", type=int, default=0, help="Start frame index")
    parser.add_argument("-e", "--end_frame",   type=int, default=-1, help="End frame index (default: last)")
    args = parser.parse_args()

    with gsd.hoomd.open(args.input, 'r') as traj:
        nframes   = len(traj)
        end_frame = nframes - 1 if args.end_frame < 0 else args.end_frame

        all_angles = []

        for frame_idx in range(args.start_frame, end_frame + 1):
            frame = traj[frame_idx]
            box   = frame.configuration.box[:3]
            pos   = frame.particles.position
            img   = frame.particles.image

            # unwrapped positions
            pos_unwrapped = pos + img * box

            # Identify all chains for this frame:
            for chain_indices in connected_components(frame.bonds.group):
                chain_pos = pos_unwrapped[chain_indices]
                b = np.diff(chain_pos, axis=0)

                for i in range(len(b) - 1):
                    # Reverse the first bond vector to get a "standard" internal angle
                    u = -b[i]    # -(p[i+1] - p[i])
                    v =  b[i+1]  #   p[i+2] - p[i+1]
                    ang = angle_between(u, v)
                    all_angles.append(ang)

    # Plot a histogram of all angles (0° to 180°)
    plt.hist(all_angles, bins=180, range=(0, 180), edgecolor='black')
    plt.xlabel("Angle (degrees)")
    plt.ylabel("Frequency")
    plt.title("Internal Angle Distribution")
    plt.tight_layout()
    plt.show()

if __name__ == "__main__":
    main()
```

**2. The second script plots the evoluton of the distribution of the angles over selected frames**

```python
#!/usr/bin/env python3
"""
INTERNAL BOND ANGLE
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

def angle_between(v1, v2):
    norm1, norm2 = np.linalg.norm(v1), np.linalg.norm(v2)
    if norm1 == 0 or norm2 == 0:
        return np.nan
    cos_val = np.dot(v1 / norm1, v2 / norm2)
    return np.degrees(np.arccos(np.clip(cos_val, -1.0, 1.0)))

# Smoothing support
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

def smooth_pdf(angles, bins):
    """
    Hard-coded smoothing approach.
      - bw_method = "scott" for gaussian_kde
      - sigma = 2.0 for manual smoothing
    """
    bw_method = "scott"
    sigma = 2.0
    grid = np.linspace(0, 180, bins)

    if HAVE_SCIPY:
        kde = gaussian_kde(angles, bw_method=bw_method)
        return grid, kde(grid)

    counts, edges = np.histogram(angles, bins=bins, range=(0,180), density=True)
    k = gaussian_kernel(sigma)
    smoothed = np.convolve(counts, k, mode="same")
    centres = 0.5*(edges[1:] + edges[:-1])
    return centres, smoothed

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("-i","--input", required=True)
    ap.add_argument("-s","--start_frame", type=int, default=0)
    ap.add_argument("-e","--end_frame",   type=int, default=-1)
    ap.add_argument("--stride", type=int, default=1)
    ap.add_argument("--bins",   type=int, default=360)
    args = ap.parse_args()

    with gsd.hoomd.open(args.input) as traj:
        last_frame = len(traj) - 1 if args.end_frame < 0 else args.end_frame
        frames = list(range(args.start_frame, last_frame + 1, args.stride))

        # Hard-coded color map
        cmap = cm.get_cmap("turbo", len(frames))

        total_angles = 0
        all_angles   = []

        fig, ax = plt.subplots(figsize=(6.4, 4.8))

        for k, f in enumerate(frames):
            fr  = traj[f]
            box = fr.configuration.box[:3]
            pos = fr.particles.position + fr.particles.image * box

            frame_angles = []
            for chain in connected_components(fr.bonds.group):
                p = pos[chain]
                b = np.diff(p, axis=0)

                # Key difference: angle computed with -b[i] and b[i+1]
                for i in range(len(b) - 1):
                    u = -b[i]
                    v =  b[i+1]
                    ang = angle_between(u, v)
                    frame_angles.append(ang)

            total_angles += len(frame_angles)
            all_angles.extend(frame_angles)

            x, y = smooth_pdf(frame_angles, args.bins)
            ax.plot(x, y, color=cmap(k), lw=1.2)

        avg_theta = np.nanmean(all_angles)
        avg_cos   = np.nanmean(np.cos(np.radians(all_angles)))

        ax.set_xlabel("Angle (°)")
        ax.set_ylabel("Probability density")
        ax.set_title("Smoothed angle-distribution evolution")
        ax.set_xlim(0, 180)
        fig.tight_layout()

        # Add colorbar for frame indices
        norm = plt.Normalize(vmin=frames[0], vmax=frames[-1])
        sm   = cm.ScalarMappable(cmap=cmap, norm=norm)
        sm.set_array([])
        cbar = fig.colorbar(sm, ax=ax, pad=0.03)
        cbar.set_label("Frame index")

        plt.show()

if __name__ == "__main__":
    main()
```

---

## 3. Scripts for the Exterior (Turning) Angle

*2 scripts for the External/Turning Angle are provided below*

**1. The first script plots the average distribution of exterior angles over selected frames**

```python
#!/usr/bin/env python3
"""
This script computes the "external" or "turning" angle between consecutive bond vectors:
    v1 = p[i+1] - p[i]
    v2 = p[i+2] - p[i+1]

A perfectly linear chain yields 0° (v1 and v2 are parallel).
We accumulate angles over the specified frames and then plot a histogram.
"""
import argparse
import numpy as np
import gsd.hoomd
import matplotlib.pyplot as plt
from collections import defaultdict

def connected_components(bond_list):
    neighbors = defaultdict(set)
    seen = set()
    for bond in bond_list:
        a, b = bond
        neighbors[a].add(b)
        neighbors[b].add(a)

    def component(node, neighbors=neighbors, seen=seen, see=seen.add):
        nodes = {node}
        next_node = nodes.pop
        while nodes:
            node = next_node()
            see(node)
            nodes |= neighbors[node] - seen
            yield node

    for node in neighbors:
        if node not in seen:
            yield sorted(component(node))

def angle_between(v1, v2):
    norm1 = np.linalg.norm(v1)
    norm2 = np.linalg.norm(v2)
    if norm1 == 0 or norm2 == 0:
        return np.nan
    dot_val = np.dot(v1 / norm1, v2 / norm2)
    return np.degrees(np.arccos(np.clip(dot_val, -1.0, 1.0)))

def main():
    parser = argparse.ArgumentParser(description="Compute external (turning) angles over all frames.")
    parser.add_argument("-i", "--input", required=True, help="Input GSD/HOOMD trajectory")
    parser.add_argument("-s", "--start_frame", type=int, default=0, help="Start frame index")
    parser.add_argument("-e", "--end_frame",   type=int, default=-1, help="End frame index (default: last)")
    args = parser.parse_args()

    with gsd.hoomd.open(args.input, 'r') as traj:
        nframes   = len(traj)
        end_frame = nframes - 1 if args.end_frame < 0 else args.end_frame

        all_angles = []

        for frame_idx in range(args.start_frame, end_frame + 1):
            frame = traj[frame_idx]
            box   = frame.configuration.box[:3]
            pos   = frame.particles.position
            img   = frame.particles.image

            # unwrapped positions
            pos_unwrapped = pos + img * box

            # Identify all chains for this frame:
            for chain_indices in connected_components(frame.bonds.group):
                # chain_indices is already sorted by connected_components
                chain_pos = pos_unwrapped[chain_indices]
                # consecutive bond vectors in "forward" direction
                b = np.diff(chain_pos, axis=0)

                for i in range(len(b) - 1):
                    v1 = b[i]     # p[i+1] - p[i]
                    v2 = b[i+1]   # p[i+2] - p[i+1]
                    ang = angle_between(v1, v2)
                    all_angles.append(ang)

    # Plot a histogram of all angles (0° to 180°)
    plt.hist(all_angles, bins=180, range=(0, 180), edgecolor='black')
    plt.xlabel("Angle (degrees)")
    plt.ylabel("Frequency")
    plt.title("External/Turning Angle Distribution")
    plt.tight_layout()
    plt.show()

if __name__ == "__main__":
    main()
```


**2. The second script plots the evoluton of the distribution of the external/turning angles over selected frames**

```python
#!/usr/bin/env python3
"""
TURNING/EXTERNAL ANGLE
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

def angle_between(v1, v2):
    norm1, norm2 = np.linalg.norm(v1), np.linalg.norm(v2)
    if norm1 == 0 or norm2 == 0:
        return np.nan
    cos_val = np.dot(v1 / norm1, v2 / norm2)
    return np.degrees(np.arccos(np.clip(cos_val, -1.0, 1.0)))

# Smoothing support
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

def smooth_pdf(angles, bins):
    """
    Hard-coded smoothing approach.
      - bw_method = "scott" for gaussian_kde
      - sigma = 2.0 for manual smoothing
    """
    bw_method = "scott"
    sigma = 2.0
    grid = np.linspace(0, 180, bins)

    if HAVE_SCIPY:
        kde = gaussian_kde(angles, bw_method=bw_method)
        return grid, kde(grid)

    counts, edges = np.histogram(angles, bins=bins, range=(0,180), density=True)
    k = gaussian_kernel(sigma)
    smoothed = np.convolve(counts, k, mode="same")
    centres = 0.5*(edges[1:] + edges[:-1])
    return centres, smoothed

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("-i", "--input", required=True)
    ap.add_argument("-s","--start_frame", type=int, default=0)
    ap.add_argument("-e","--end_frame",   type=int, default=-1)
    ap.add_argument("--stride", type=int, default=1)
    ap.add_argument("--bins",   type=int, default=360)
    args = ap.parse_args()

    with gsd.hoomd.open(args.input) as traj:
        last_frame = len(traj) - 1 if args.end_frame < 0 else args.end_frame
        frames = list(range(args.start_frame, last_frame + 1, args.stride))

        # Hard-coded color map
        cmap = cm.get_cmap("turbo", len(frames))

        total_angles = 0
        all_angles   = []

        fig, ax = plt.subplots(figsize=(6.4, 4.8))

        for k, f in enumerate(frames):
            fr  = traj[f]
            box = fr.configuration.box[:3]
            pos = fr.particles.position + fr.particles.image * box

            frame_angles = []
            for chain in connected_components(fr.bonds.group):
                p = pos[chain]
                b = np.diff(p, axis=0)
                for i in range(len(b) - 1):
                    ang = angle_between(b[i], b[i+1])
                    frame_angles.append(ang)

            total_angles += len(frame_angles)
            all_angles.extend(frame_angles)

            x, y = smooth_pdf(frame_angles, args.bins)
            ax.plot(x, y, color=cmap(k), lw=1.2)

        avg_theta = np.nanmean(all_angles)
        avg_cos   = np.nanmean(np.cos(np.radians(all_angles)))

        ax.set_xlabel("Angle (°)")
        ax.set_ylabel("Probability density")
        ax.set_title("Smoothed angle-distribution evolution")
        ax.set_xlim(0, 180)
        fig.tight_layout()

        # Add colorbar for frame indices
        norm = plt.Normalize(vmin=frames[0], vmax=frames[-1])
        sm   = cm.ScalarMappable(cmap=cmap, norm=norm)
        sm.set_array([])
        cbar = fig.colorbar(sm, ax=ax, pad=0.03)
        cbar.set_label("Frame index")

        plt.show()

if __name__ == "__main__":
    main()

```
---

## 4. Usage & Calculation Steps

Regardless of which angle definition is used, the general structure of the calculation is as follows:

1. **Read the GSD File**  
   - The script opens the GSD trajectory, determines the total number of frames, and reads the **bond data** in the first frame to identify chain boundaries.

2. **Identify Chains**  
   - Connected components function uses a node representation of the particles to split them into chains.

3. **Loop Over the Chosen Frames**  
   - For each frame in the selected range, the script loads **wrapped** positions and **image flags** from the GSD file.  
   - It **unwraps** each position by adding the simulation box size multiplied by the stored image count (assuming an orthorhombic box).

4. **Compute Angles**  
   - Within each chain, the script loops over triplets of consecutive particles \((j, j+1, j+2)\).  
   - It forms two bond vectors, each connecting the middle particle to one of its neighbors, and calculates the angle in degrees between these vectors.

5. **Accumulate and Plot**  
   - Angles from all chains and all frames are collected into a single list.  
   - The script typically plots a histogram of these angles from 0° to 180°.

---

## 5. Test Cases

To verify your ADF scripts, you can create small test systems with well-defined angles:

- **Linear, Rigid Rods:**  
  - If you have parallel, straight chains, you should get a peak at 0° for the **exterior** (turning) angle definition, or a peak at 180° for the **interior** (bond) angle definition.

- **Hilbert Curves (or 90° turns):**  
  - This geometry would yield a strong peak at ~90° in either angle definition.

- **Other Controlled Angles:**  
  - If you place consecutive bonds at 120°, you should see a corresponding peak in your histogram.


![](https://github.com/tzortziskoul/images/blob/main/parallel_chains.png)
![](https://github.com/tzortziskoul/images/blob/main/hilbert_chains.png)

---
## 6. Distribution of Angles — Internal Angle vs External (Turning) Angle

These two plots illustrate how perfectly parallel chains appear under each angle definition. 
In the **internal‑angle (bond‑angle)** view, a straight chain peaks at 180°, 
while in the **external (turning) angle** view, it peaks at 0°.

| **Internal Angle of the Parallel Chains configuration** | **External (Turning) Angle of the Parallel Chains configuration** |
|:--------------------------------------------------------:|:------------------------------------------------------------------:|
| ![](https://github.com/tzortziskoul/images/blob/main/internal_angle_distribution.png) | ![](https://github.com/tzortziskoul/images/blob/main/turning_angle_distribution.png) |


---
## 7. Common Pitfalls and Limitations

1. **Linear-Only Chain Identification**  
   - If you rely on the simplistic method of finding breaks in bonds (looking at consecutive bond indices), it may fail for branched or star polymers.  
   - Use a *connected components* approach for more general polymer architectures.

2. **Box Tilt**  
   - The scripts assume an orthorhombic (non-tilted) box for unwrapping.  
   - For tilted boxes, you should either transform coordinates to an orthorhombic shape or implement a more advanced unwrapping approach.

3. **Stored Image Flags**  
   - Accurate unwrapping requires that **image flags** are saved in the GSD file.  
   - If the file does not contain images, the script cannot correctly unwrap bond vectors.

4. **Dynamic Bond Breaking**  
   - The scripts do not handle frames where the bond topology changes (bond formation or scission).  
   - Ensure the bond connectivity is stable if you use them over many frames.

5. **Choosing the Angle Definition**  
   - Be consistent about which definition (interior vs. exterior) you want to use, and note how a straight chain appears (0° or 180°).

---

## 8. References

- K. Kremer & G. S. Grest, *Dynamics of Entangled Linear Polymer Melts: A Molecular-Dynamics Simulation*, J. Chem. Phys. **92**, 5057–5086 (1990).  
- M. Rubinstein & R. H. Colby, *Polymer Physics*, Oxford University Press, New York (2003).

---
