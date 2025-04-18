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

# frames 500‑509 
python c_infinity.py traj.gsd --start 500 --end 509

# single frame
python c_infinity.py traj.gsd
```

The script prints results and also creates `traj_cinfty.txt` containing:  
* list of analysed frames  
* number of angles  
* ⟨θ⟩ in degrees  
* ⟨cos θ⟩  

---

## Code

```python

"""
Compute Flory’s characteristic ratio C∞ from one or more frames of a GSD file
using the **geometric angle between consecutive bond vectors**.

Usage examples
--------------
# last 10 frames
python c_infinity.py traj.gsd --last 10

# frames 500‑509
python c_infinity.py traj.gsd --start 500 --end 509
"""

import argparse
import pathlib
from collections import defaultdict
import numpy as np
import gsd.hoomd

#identify separate chains
def connected_components(bond_pairs):
    R"""
    merges lists with common elements

    args: bonds from configuration (frame.bonds.group)

    returns: list of connected particles by id

    Works for consecutive and non‑consecutive ids.
    """
    neighbors = defaultdict(set)
    seen = set()
    for each in bond_pairs:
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

# geometric angle calculation
def angle_between(v1, v2):
    """Return angle (degrees) between vectors v1 and v2."""
    n1, n2 = np.linalg.norm(v1), np.linalg.norm(v2)
    if n1 == 0 or n2 == 0:
        raise ValueError("zero‑length vector")
    cos_val = np.dot(v1 / n1, v2 / n2)
    return np.degrees(np.arccos(np.clip(cos_val, -1.0, 1.0)))


# unwrap coordinates
def unwrap(pos, img, box):
    return pos + img * box[:3]


# cosθ for one chain (uses the validated angle_between)
def cosines_between_adjacent_bonds(chain_pos):
    b = np.diff(chain_pos, axis=0)          # bond vectors
    if len(b) < 2:
        return np.empty(0)
    angles_deg = [
        angle_between(b[i], b[i + 1]) for i in range(len(b) - 1)
    ]
    return np.cos(np.radians(angles_deg))


def analyse_frames(gsd_path, frames):
    cos_vals = []
    with gsd.hoomd.open(gsd_path, "r") as traj:
        n_snap = len(traj)
        frames = [f if f >= 0 else n_snap + f for f in frames]  # allow negatives
        for f in frames:
            snap = traj[f]
            pos = unwrap(
                snap.particles.position,
                snap.particles.image,
                snap.configuration.box[0:3],
            )
            for ids in connected_components(snap.bonds.group):
                cos_vals.extend(cosines_between_adjacent_bonds(pos[ids]))

    cos_vals = np.asarray(cos_vals)
    cos_avg  = cos_vals.mean()
    ang_avg  = np.degrees(np.arccos(np.clip(cos_avg, -1, 1)))
    C_inf    = (1 + cos_avg) / (1 - cos_avg)
    return dict(n_angles=int(cos_vals.size),
                cos_avg=cos_avg,
                ang_avg=ang_avg,
                C_inf=C_inf)


# main script
def main():
    ap = argparse.ArgumentParser(description="C∞ from GSD trajectory frames.")
    ap.add_argument("gsd", help="input GSD file")
    g = ap.add_mutually_exclusive_group()
    g.add_argument("--last",  type=int, metavar="N", help="analyse last N frames")
    g.add_argument("--start", type=int, metavar="S", help="first frame (inclusive)")
    ap.add_argument("--end",  type=int, metavar="E",
                    help="last frame (inclusive, needs --start)")
    args = ap.parse_args()

    with gsd.hoomd.open(args.gsd, "r") as tmp:
        n_tot = len(tmp)

    if args.last:
        frames = list(range(n_tot - args.last, n_tot))
    elif args.start is not None:
        end = args.end if args.end is not None else n_tot - 1
        frames = list(range(args.start, end + 1))
    else:
        frames = [-1]                      # default = last frame

    stats = analyse_frames(args.gsd, frames)

    # console output
    print(f"frames analysed : {frames}")
    print(f"angles analysed : {stats['n_angles']}")
    print(f"<θ> (deg)       : {stats['ang_avg']:.6f}")
    print(f"<cos θ>         : {stats['cos_avg']:.6f}")
    print(f"C∞              : {stats['C_inf']:.6f}")

    # summary file
    out = pathlib.Path(args.gsd).with_suffix("").as_posix() + "_cinfty.txt"
    with open(out, "w") as fh:
        fh.write(
            "C_infinity analysis summary\n"
            f"GSD file          : {args.gsd}\n"
            f"Frames analysed   : {frames}\n"
            f"Number of angles  : {stats['n_angles']}\n"
            f"Average θ (deg)   : {stats['ang_avg']:.6f}\n"
            f"Average cos θ     : {stats['cos_avg']:.6f}\n"
            f"C_infinity        : {stats['C_inf']:.6f}\n"
        )
    print(f"summary written → {out}")


if __name__ == "__main__":
    main()


```