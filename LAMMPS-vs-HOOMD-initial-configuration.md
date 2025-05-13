## Box Definition Conventions

In HOOMD‑blue, the box is defined by six parameters **[Lx, Ly, Lz, xy, xz, yz]** centered at **(0,0,0)**. Particle coordinates therefore range from **-Lx/2** to **+Lx/2** (and similarly for y and z), and any triclinic tilt (**xy, xz, yz**) applies about that center.

In LAMMPS, the box is set by its lower/upper bounds **xlo xhi, ylo yhi, zlo zhi,** with the origin at the lower corner (**xlo, ylo, zlo**). Coordinates run from **xlo** up to **xhi**, etc., and triclinic boxes use additional tilt factors but remain referenced to that corner.

Coordinate conversion from LAMMPS → HOOMD:

**x_HOOMD = x_LAMMPS - (xhi - xlo)/2**

**y_HOOMD = y_LAMMPS - (yhi - ylo)/2**

**z_HOOMD = z_LAMMPS - (zhi - zlo)/2**

## Initial Configuration

Many times when one wants to verify or validate that a measurement is properly done with HOOMD, it is good to run a similar test simulation on LAMMPS, especially in new plugins that still need testing ( SLLOD plugin, for example).

In order to produce as close to identical simulation, a good practice is to generate the initial configuration using the same file. There are many packages that can do this work for **LAMMPS**, for example MAPS Scienomics can do this task, packmol, etc.

---

1. First, download packmol : `conda install -c conda-forge packmol`


2. Define a single-atom template - Just one line of XYZ:

<pre>
1
A   0.0   0.0   0.0
</pre>

3. Pack 1000 copies into initial.xyz with Packmol
Create packmol.inp:

<pre>
tolerance 2.0
filetype xyz
output   initial.xyz

structure atom.xyz
  number  1000
  inside  box 0.0 0.0 0.0  13.0 13.0 13.0
end structure
</pre>

4. Run:

`packmol < packmol.inp`

5. Convert `initial.xyz` → LAMMPS `data.lmp`
This file can now be loaded on the lammps input file to generate the initial configuration needed ( for an LJ fluid for example).

After this you’ll have a standard data.lmp ready for your LAMMPS run.

---
## Convert to gsd file for HOOMD
Here is one script that can read the initial configuration generated from a **LAMMPS** file and convert it to a configuration suitable to start in  **HOOMD** :

```python

#!/usr/bin/env python3
import numpy as np
import gsd.hoomd

# — parameters —
N     = 1000 # change accordingly
L     = 13.0 # change box size
halfL = L/2.0 

# — read & shift LAMMPS coords —
pos = []
with open('data.lmp','r') as f:
    # skip to “Atoms” block
    for line in f:
        if line.strip().startswith('Atoms'):
            next(f)
            break
    for _ in range(N):
        _,_,x,y,z = f.readline().split()
        pos.append((float(x)-halfL,
                    float(y)-halfL,
                    float(z)-halfL))
pos = np.array(pos)

# — build a GSD frame (not hoomd.Snapshot) —
frame = gsd.hoomd.Frame()
frame.particles.N        = N
frame.particles.position = pos
frame.configuration.box  = [L, L, L, 0.0, 0.0, 0.0]

# — write it out —
with gsd.hoomd.open(name='init_centered.gsd', mode='w') as traj:
    traj.append(frame)
```


If one wants to get more details about the LAMMPS input files, this is a useful guide : https://lammpstutorials.github.io/index.html