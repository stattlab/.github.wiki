The script at the end of the page is an example of how to map a triclinic (sheared) GSD trajectory into an orthorhombic or cubic box. 
It uses the original box’s cell vectors to do the transformation and then reapplies wrapping and image flags so that all particles lie within the standard  interval.
 
- **Box options**:  
  - **Orthorhombic**: Remove tilt, keep original box lengths.  
  - **Cubic**: Rescale to a cube with edge length \(V^{1/3}\), where \(V\) is the original box volume.  
- **Frame selection**: Write every *Nᵗʰ* frame with `--stride N`.


```python
#!/usr/bin/env python3
import argparse, copy, sys
import gsd.hoomd, numpy as np


def parse_cli():
    p = argparse.ArgumentParser("Affine map of triclinic GSD to cubic/ortho box.")
    p.add_argument("-i","--in", dest="input_file", required=True)
    p.add_argument("-o","--out", dest="output_file", required=True)
    p.add_argument("--stride", type=int, default=1)
    p.add_argument("--no-unwrap", action="store_false", dest="unwrap")
    p.add_argument("--cubic", action="store_true")
    return p.parse_args()


def box_to_matrix(box):
    Lx,Ly,Lz,xy,xz,yz = box
    return np.array([[Lx, xy, xz],[0, Ly, yz],[0, 0, Lz]])


def matrix_to_box(B):
    return np.array([B[0,0], B[1,1], B[2,2], 0.0, 0.0, 0.0])


def wrap_and_images(pos, L):
    s = pos / L
    img = np.floor(s + 0.5).astype(np.int32)
    pos -= img * L
    return pos, img


def transform_snapshot(snap, make_cubic, unwrap):
    A = box_to_matrix(snap.configuration.box)
    if make_cubic:
        Lc = np.cbrt(np.linalg.det(A))
        B = np.eye(3)*Lc
    else:
        B = np.diag(snap.configuration.box[:3])
    T = B @ np.linalg.inv(A)

    pos = snap.particles.position.copy()
    if unwrap and hasattr(snap.particles, "image"):
        pos += snap.particles.image @ A

    pos_new = (T @ pos.T).T
    L = np.diag(B)
    pos_new, img_new = wrap_and_images(pos_new, L)

    for prop in ("velocity","acceleration","force"):
        if hasattr(snap.particles, prop):
            setattr(snap.particles, prop, (T @ getattr(snap.particles, prop).T).T)

    snap.particles.position[:] = pos_new
    if hasattr(snap.particles, "image"):
        snap.particles.image[:] = img_new
    snap.configuration.box = matrix_to_box(B)
    return snap


def main():
    args = parse_cli()
    with gsd.hoomd.open(args.input_file, 'r') as fin, \
         gsd.hoomd.open(args.output_file, 'w') as fout:
        for i, snap in enumerate(fin):
            if i % args.stride: continue
            if (snap.configuration.box[3:]==0).all() and not args.cubic:
                fout.append(snap); continue
            newsnap = transform_snapshot(copy.deepcopy(snap),
                                         make_cubic=args.cubic,
                                         unwrap=args.unwrap)
            fout.append(newsnap)
            if i==0:
                sys.stderr.write(f"Affine map: {'cubic' if args.cubic else 'ortho'} box unwrap={args.unwrap}\n")
    sys.stderr.write("DONE\n")

if __name__ == "__main__":
    main()

```

### Usage
```bash
python unwrap_affine.py \
  -i input.gsd \
  -o output.gsd \
  [--cubic] [--stride N] [--no-unwrap]