###### How to perform a simulation with linear shear flow - SLLOD boundary conditions {#how_to_perform_a_simulation_with_linear_shear_flow___sllod_boundary_conditions}

We can run simulations of systems under flow in two ways:

` - Using LAMMPS`\
` - Using HOOMD-blue`

In order to simulate a system under flow using HOOMD-blue, we use
azplugins. Azplugins is a component (plugin) for HOOMD-blue, which
expands its functionality for tackling a variety of problems in soft
matter physics. It is hosted on GitHub. In azplugins, shear couette flow
is implemented, and the SLLOD boundary conditions that must be used with
box deformation are also implemented. Sllod boundary conditions are
explained [here](concepts:sllod "wikilink").

##### LAMMPS

LAMMPS (Large-scale Atomic/Molecular Massively Parallel Simulator) is a
simulation toolkit frequently used for molecular dynamics (MD)
simulations. You can find guidelines for the installation process in the
Installations section. To start a simulation in LAMMPS, one must first
generate an input file describing the creation of the simulation box,
atoms, bonds angles and all potential, as well as carefully defining
every parameter that will be used in a simulation. An example of a
simple LAMMPS input file can be seen here:

`<code Bash>`{=html} variable temperature equal 0.722 variable damp
equal 1.0 \# damping parameter for NVT variable gammadot equal 0.1 \#
shear rate

units lj atom_style bond boundary p p p pair_style lj/cut/opt 2.5
pair_modify mix arithmetic shift yes

1.  box size 10\^3

region box block 0 5 0 5 0 5 units box create_box 1 box

1.  Set model parameters - WCA particles

mass 1 1 pair_coeff 1 1 1.0 1.0 1.12246

create_atoms 1 single 2.5 2.5 2.5 change_box all triclinic remap
velocity all set 0 1 0

1.  Run settings

pair_modify mix arithmetic shift yes timestep 0.001 run_style verlet

dump 1 all custom 1 sample_trajectory_one_particle.lmpdump id mol type x
y z vx vy vz dump_modify 1 sort id append no

1.  linear sllod

fix 1 all nvt/sllod temp \${temperature} \${temperature} \${damp} tchain
1 fix 2 all deform 1 xy erate \${gammadot} remap v

1.  NVT sampling

run 1000 `</code>`{=html}

This is a simple example of setting up a single particle simulation in a
box under shear. This is a very simple and straightforward case. When
one has to do with more complex systems, there is the option of using an
data file defining all the positions and velocities of the particlies.
This data file can be read by the input file at the start of the
simulation.

The #linear_sllod section is where the deformation of the box is
starting. The first line provides option for the thermostatting of the
system which in this case is Nose-Hoover thermostat. The parameters
used, which are temperature, friction and shear rate are given at the
initial lines of the input file. The second line is giving the
deformation of the box and the rate of deformation, where the erate
style is selected for this case, but there are other options for
shearing that can be found in the LAMMPS documentation at
<https://docs.lammps.org/fix_deform.html> .

##### HOOMD-blue {#hoomd_blue}

Using HOOMD-blue, we can run simulations with shear, using sllod
boundary conditions, by modifying a single hoomd script. First we import
all the libraries needed and define the paths of installation for both
hoomd and azplugins:
`import sys, os sys.path.insert(0,"/Users/``<username_home_folder>`{=html}`/hoomd-2.9.7/") sys.path.insert(0,"/Users/``<username_home_folder>`{=html}`/azplugins-1.0/azplugins/") import hoomd import hoomd.md, hoomd.data import azplugins import numpy as np`

Then, we specify the system we want to simulate ( can be a single
particle, a liquid or a polymer melt consisting of random chains).

After we define our system(s), we define all the arguments needed (
these can be number of polymer chains, temperature of the system, shear
rate etc.).

We initialize our simulation:

`<code Bash>`{=html} hoomd.context.initialize(\'\--mode=cpu
\--notice=2\') sim = hoomd.context.SimulationContext() snapshot =
hoomd.data.make_snapshot(N=Ntot,
particle_types=\[\'A\'\],bond_types=\[\'bond\'\],angle_types=\[\'angle\'\],box=hoomd.data.boxdim(Lx=L,Ly=L,Lz=L))

snapshot.particles.position\[:\] = pos

1.  1.  velocity randomization

snapshot.particles.velocity\[:\] =
np.random.normal(0.,np.sqrt(kT),size=(Ntot,3))
snapshot.particles.velocity\[:\] -=
np.average(snapshot.particles.velocity\[:\])

1.  1.  make snapshots for angles, bonds, dihedrals etc.

system = hoomd.init.read_snapshot(snapshot)

1.  MD pair interactions

nl = hoomd.md.nlist.cell() hertz = azplugins.pair.hertz(r_cut=1.0,
nlist=nl) hertz.pair_coeff.set(\'A\', \'A\', epsilon=1.0)

1.  Bond, Angle interactions

harmonic = md.bond.harmonic(name=\"bond\")
harmonic.bond_coeff.set(\'bond\', k_b, r0) harmonicangle =
md.angle.harmonic() harmonicangle.angle_coeff.set(\'angle\', k_a, t0)
`</code>`{=html}

After defining the system and interactions, we can start the simulation
of shear flow. The first step is an equilibration run with constant
energy for the system, and remove overlaps after equilibrating forces
and velocities.

`<code Bash>`{=html} hoomd.md.integrate.mode_standard(dt=0.002)

1.  1.  dt timestep can vary

nve = hoomd.md.integrate.nve(group=hoomd.group.all(),limit=0.01)

1.  if 2 particles are too close they have large force, and large
    velocity.

hoomd.run(1e4) \# remove overlaps nve.disable() `</code>`{=html}

Then, after the equilibration is under constant energy is established,
we can start the simulation of shear flow using sllod equations of
motion, with the following command. `<code Bash>`{=html} sllod =
azplugins.flow.sllod_langevin(group=hoomd.group.all(),kT=kT, seed=512,
dscale=friction_coefficient, shear_rate=gamma)

hoomd.run(1e7) `</code>`{=html}

##### Analyzing simulation {#analyzing_simulation}
