There are several reasons why you might want to modify a gsd trajectory.
A common one is for backup storage reasons, or for visualization
reasons. Sometimes it can also be necessary to modify snapshots between
hoomd-blue scripts, e.g. adding/removing particles, changing particle
types, or changing box-volumes,

## Get the a single snapshot from gsd  

One common use case is if you would like to backup your data or clean up
your project and you have written a lot equilibration snapshots into
your trajectories and did not write a separate restart gsd file. In
order to be able to delete the large equilibration gsd file, you'd need
to extract a frame (most commonly the last frame) and save it in a new,
separate gsd file.

```Python

import numpy as np 
import sys 
import gsd, gsd.hoomd 

Add code 
```

## Trim snapshots from gsd  

Similarly to the section above, you might have run a simulation with too
many snapshots, and you wish to only keep some of them. This can be
useful for trimming down from the beginning or end of the trajectory, as
well as keeping every n-th frame only. All of this can reduce the file
size substantially.

```Python
Add code 
```

## Modify gsd to contain some more properties in the gsd file 

```Python
Add code 
```

## Modify velocity components to contain some property  

The configuration viewer [vmd](configuration_viewers ) (as
well as others) only reads in limited information from each frame in a
trajectory, but it does read positions and velocities, It can be quite
difficult (but possible) to compute properties of particles with the
build in Tcl language, so you might want to use Python and python
packages instead. A commonly used trick for this is to use Python to
calculate a per-particle property of some kind and then write its value
into a velocity component. This way, you can see/color the snapshots by
this property using color gradients and build in options intended for
velocities. 

**Note: ** if you use hoomd 4 with gsd and Ovito, see chapter above for how to do this 
in a much easier way without modifying velocity (or other fields).


```Python
Add code 
```


## Convert configuration files to different formats  

### lammps dump --> gsd  

This only reads the last configuration and writes it to a gsd file.
It's easily modified to convert the whole trajectory by writing gsd
snapshots inside the while-loop instead of after it. Lammps dump files
contain no bond information, so that is lost. One can implement a
bond-generation algorithm (based on other information or distance) in
this as well, but that will depend on the simulation/situation. Particle
names for the types are invented starting from capital letters, e.g.
A=0, B=1, C=2,\... 


`<code Python>`{=html} import numpy as np import
gsd.hoomd import argparse import string

parser = argparse.ArgumentParser(description=\'Get last snapshot from a
dump trajectory\')

non_opt = parser.add_argument_group(\'mandatory arguments\')

non_opt.add_argument(\'-i\',\'\--input\', metavar=\"`<dump>`{=html}\",
type=str,dest=\'input_file\', required=True,

`   help="gsd file to extract from")`

non_opt.add_argument(\'-o\',\'\--out\', metavar=\'`<gsd>`{=html}\',
dest=\'output_file\', required=True,

`                  help='Name for the output gsd for saving the last snapshot')`

args = parser.parse_args() input_file = args.input_file output_file =
args.output_file

print(\"Creating snapshot from gsd trajectory:\") t =
gsd.hoomd.open(name=output_file, mode=\'wb\')
print(\"Input:\",input_file) print(\"Output:\",output_file)

with open(input_file) as f:

`   while True: 
`       line=f.readline() 
`       if line.strip() == "ITEM: TIMESTEP": 
`           nexline=f.readline() 
`           timestep = int(nexline.strip()) 
`           coords=[] 
`           read = False 
`       if "ITEM: NUMBER OF ATOMS" in line: 
`           nexline=f.readline() 
`           num =int(nexline.strip()) 
`       if "ITEM: BOX" in line: 
`           lx=float(f.readline().strip().split()[1])*2 
`           ly=float(f.readline().strip().split()[1])*2 
`           lz=float(f.readline().strip().split()[1])*2 
`       if "ITEM: ATOM" in line: 
`           for i in range(num): 
`               nextline=f.readline() 
`               coords.append(nextline.strip().split()) 
`           read = True 
`       if read == True: 
`           box=np.array([lx,ly,lz]) 
`           coords=np.asarray(coords) 
`       if not line: break`

type_ids=(coords.T\[-4:-3\].T).astype(np.int)
positions=(coords.T\[-3:\].T).astype(np.float)

1.  invent particle type names

u = np.unique(type_ids) letter_list = \[string.ascii_uppercase\[a\] for
a in u\]

1.  make a new gsd frame

s1 = gsd.hoomd.Snapshot() s1.configuration.step=timestep
s1.configuration.box=np.array(\[box\[0\],box\[1\],box\[2\],0,0,0\])
s1.configuration.dimensions=3 s1.particles.types=letter_list

1.  if bonds exists or can be generated:
2.  s1.bonds.N=len(bonds)
3.  s1.bonds.types=\[\'bond\'\]
4.  s1.bonds.typeid=np.zeros(len(bonds))
5.  s1.bonds.group =bonds

s1.particles.N=len(positions) s1.particles.typeid=type_ids
s1.particles.position=positions

1.  s1.particles.velocity = np.zeros_like(positions) #if velocity
    exists, it can be written here
2.  s1.particles.image = np.zeros_like(positions)

t.append(s1) print(\"DONE\") `</code>`{=html}

## gsd --> lammps dump  

=

This converts the last configuration in a gsd file into a lammps dump
file. It\'s easily modified to take any snapshot by changing the index
for the frame or by looping over the gsd trajectory. There is no bond
info in the lammps file, so that info is lost. Depending on the details
the particle id might need to be shifted by +1 (hoomd starts counting
from 0 , lammps starts from 1). `<code Python>`{=html} import numpy as
np import gsd.hoomd import argparse

parser = argparse.ArgumentParser(description=\'Get last snapshot from a
gsd trajectory\')

non_opt = parser.add_argument_group(\'mandatory arguments\')

non_opt.add_argument(\'-i\',\'\--input\', metavar=\"`<gsd>`{=html}\",
type=str,dest=\'input_file\', required=True,

`   help="gsd file to extract from")`

non_opt.add_argument(\'-o\',\'\--out\', metavar=\'`<dump>`{=html}\',
dest=\'output_file\', required=True,

`                  help='Name for the output dump for saving the last snapshot')`

args = parser.parse_args() input_file = args.input_file output_file =
args.output_file

print(\"Creating snapshot from gsd trajectory:\") in_file =
gsd.fl.GSDFile(name=input_file, mode=\'rb\', application=\'gsd.hoomd
\' + gsd.\_\_version\_\_, schema=\'hoomd\', schema_version=\[1,4\])
print(\"Input:\",input_file) trajectory =
gsd.hoomd.HOOMDTrajectory(in_file) print(\"Output:\",output_file)

fout = open(output_file,\'w\') frame = trajectory\[-1\] \# take last
snapshot

timestep = frame.configuration.step Box = frame.configuration.box\[0:3\]

fout.write(\"ITEM: TIMESTEP\\n\") fout.write(\"%d\\n\"%timestep)
fout.write(\"ITEM: NUMBER OF ATOMS\\n\")
fout.write(\"%d\\n\"%len(frame.particles.position)) fout.write(\"ITEM:
BOX BOUNDS xy xz yz pp pp pp\\n\") fout.write(\"%f %f
0.0\\n\"%(-Box\[0\]/2.0,Box\[0\]/2.0)) fout.write(\"%f %f
0.0\\n\"%(-Box\[1\]/2.0,Box\[1\]/2.0)) fout.write(\"%f %f
0.0\\n\"%(-Box\[2\]/2.0,Box\[2\]/2.0)) fout.write(\"ITEM: ATOMS id molid
x y z\\n\")

for i,p in enumerate(frame.particles.position):

`   fout.write("%d %d %f %f %f\n"%(i,frame.particles.typeid[i],p[0],p[1],p[2]))`

print(\"DONE\") `</code>`{=html}
