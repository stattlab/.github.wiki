# Flory Characteristic Ratio

The characteristic ratio quantifies chain stiffness:

$$
C_\infty = \frac{\langle R^2\rangle_{\text{}}}{N b^2}
          = \frac{1 + \langle \cos\theta \rangle}
                 {1 - \langle \cos\theta \rangle},
$$

where $b$ is the bond length and $\theta$ is the interior angle between consecutive bonds.
Computing $C_\infty$ therefore reduces to an ensemble average of cos θ.

---

## Algorithm

1. **Load frames** from a GSD trajectory.  
2. **Unwrap coordinates**.  
3. **Identify each polymer** by connectivity (`connected_components`).  
4. **Compute cos θ** for every internal angle of every chain.  
5. **Average** over the chosen frames.  
6. **Write a summary** file alongside the trajectory.

---

## Usage

```bash
# last 10 frames of traj.gsd
python c_infinity.py traj.gsd --last 10

# frames 500‑509 (inclusive)
python c_infinity.py traj.gsd --start 500 --end 509

# single frame (default = last)
python c_infinity.py traj.gsd
```

The script prints results and also creates `traj_cinfty.txt` containing:  
* list of analysed frames  
* number of angles  
* ⟨θ⟩ in degrees  
* ⟨cos θ⟩  
* \(C_\infty\)

---

## Code

```python

"""
Compute ⟨cos θ⟩ and Flory’s characteristic ratio C∞ for one frame of a GSD file.

Usage
-----
python c_infinity.py file.gsd [frame_index]
  • frame_index (optional, default = -1) chooses the snapshot; -1 = last.
"""

import sys
from collections import defaultdict
import numpy as np
import gsd.hoomd

# split the polymer into chains
def connected_components(lists):
    R"""
    merges lists with common elements

    args: bonds from configuration (frame.bonds.group)

    returns: list of connected particles by id

    Useful for finding bonded particles in a configuration, tested for
    linear polymers with consecutive bonds (0-1-2-3-4-5, 6-7-8-9-10,..)
    and non consecutive ids ( 0-5-6-8-10, 1-4-3-2-9,...) but no other
    configuration yet. Works with ints as well as str.
    """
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

# unwrap the coordinates
def unwrap(pos, img, box):
    return pos + img * box[:3]


def cosines_between_adjacent_bonds(chain_pos):
    """Return 1‑D array of cosθ for a single linear chain."""
    bonds = np.diff(chain_pos, axis=0)  # r_{i+1}-r_i
    if len(bonds) < 2:
        return np.empty(0)
    b1 = bonds[:-1] / np.linalg.norm(bonds[:-1], axis=1, keepdims=True)
    b2 = bonds[1:]  / np.linalg.norm(bonds[1:],  axis=1, keepdims=True)
    return np.einsum("ij,ij->i", b1, b2)


#main routine
def main(gsd_file, frame=-1):
    with gsd.hoomd.open(gsd_file, "r") as traj:
        snap = traj[frame]
        pos = unwrap(
            snap.particles.position,
            snap.particles.image,
            snap.configuration.box[0:3],
        )
        # identify every polymer via connected_components
        chains = connected_components(snap.bonds.group)

        # accumulate cosines
        cos_vals = []
        for ids in chains:
            cos_vals.extend(cosines_between_adjacent_bonds(pos[ids]))

        cos_vals = np.asarray(cos_vals)
        cos_avg = cos_vals.mean()
        C_inf   = (1 + cos_avg) / (1 - cos_avg)

        print(f"angles analysed : {cos_vals.size}")
        print(f"<cos θ>         : {cos_avg: .6f}")
        print(f"C∞              : {C_inf: .4f}")


if __name__ == "__main__":
    if len(sys.argv) < 2:
        sys.exit("Usage: python c_infinity.py file.gsd [frame_index]")
    gsd_path  = sys.argv[1]
    frame_idx = int(sys.argv[2]) if len(sys.argv) > 2 else -1
    main(gsd_path, frame_idx)

```