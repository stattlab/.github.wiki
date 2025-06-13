# Viscosity Calculation Overview

This documentation outlines the methodology used to compute shear viscosity in Lennard-Jones fluids via molecular dynamics simulations. Three distinct methods are implemented:

- The **Green-Kubo method**, based on equilibrium stress autocorrelations.
- The **SLLOD algorithm**, a non-equilibrium technique applying homogeneous shear.
- The **Müller-Plathe (reverse perturbation)** approach, which generates flow via momentum exchange.

Each method is applied using both **HOOMD-blue** and **LAMMPS**, ensuring consistency across software platforms and validating implementation accuracy. The systems are initialized with identical configurations, matched densities and temperatures, and comparable thermostatting where appropriate.

Simulations were run for a range of temperatures at fixed number density (`rho = 0.8442`) in a cubic box (`L = 10`), yielding a robust dataset for method comparison.

---

## Goals of This Documentation

- Provide a validated protocol for computing shear viscosity using three standard methods.
- Enable direct comparison between HOOMD-blue and LAMMPS outputs at matched state points.
- Highlight the corrections, analysis strategies, and pitfalls unique to each method.
- Archive scripts, analysis tools, and representative figures for reuse and verification.

---

## Key Considerations Across All Methods

Before detailing each approach, the following practices were applied consistently:

- **Consistent initial conditions**:  
  All simulations begin from the same particle configurations and velocity distributions (Maxwell-Boltzmann at specified `T`). This removes artifacts due to sampling bias across methods.

- **Controlled state points**:  
  All simulations use reduced units with Lennard-Jones parameters set to unity. Density and temperature are kept fixed to isolate method effects.

- **Validation against theory**:  
  For each method, we confirm that the relevant profiles—velocity, pressure, temperature—satisfy theoretical expectations (e.g., linear shear flow in SLLOD).

- **Thermodynamic corrections where necessary**:  
  SLLOD simulations use a modified temperature and pressure computation to subtract streaming velocity contributions. This is critical for accurate stress-based viscosity measurements.

---

## Structure of This Page

Each of the three methods is described in detail in the following sections:

- [Green-Kubo Method](#green-kubo-method)
- [SLLOD Method](#sllod-method)
- [Müller-Plathe Method](#müller-plathe-method)

Each section includes:

- Theoretical background
- Implementation notes for both HOOMD and LAMMPS
- Critical simulation and analysis considerations
- Directory locations and analysis scripts
- Representative output figures
- Notes on validation and interpretation

In subsequent updates, each method will also link to the exact simulation and analysis scripts used to generate the results presented here.



## Green-Kubo Method

The Green-Kubo method computes the zero-shear-rate shear viscosity from equilibrium molecular dynamics simulations. It does so by integrating the autocorrelation function (ACF) of the off-diagonal stress tensor components over time:

$$
\eta = \frac{V}{k_B T} \int_0^\infty \langle P_{xy}(t) P_{xy}(0) \rangle \, dt
$$

This method does not apply external deformation. Instead, it relies on spontaneous stress fluctuations in a well-equilibrated system at equilibrium. The viscosity extracted corresponds to the linear-response limit, and is therefore directly comparable to zero-shear-rate results from non-equilibrium methods.

The Green-Kubo method is implemented here in both **LAMMPS** and **HOOMD-blue**, with matching system parameters to enable direct comparison.

---

### LAMMPS Implementation

The LAMMPS implementation takes advantage of built-in correlation and integration commands to compute viscosity during the simulation.

#### System Setup

- The simulation box is a 10 × 10 × 10 cube (in reduced LJ units), yielding a density of ρ = 0.8442.
- A total of 844 atoms are placed manually on a simple cubic grid using nested loops.
- Lennard-Jones interactions are used with a cutoff of 4.0.
- Initial velocities are drawn from a Maxwell-Boltzmann distribution at the target temperature.

#### Equilibration

The system is equilibrated using a combination of NVE integration and Langevin thermostatting. After thermalization, velocities are rescaled and the Langevin thermostat is removed to avoid interference with equilibrium fluctuations.

#### Viscosity Evaluation

Viscosity is computed **during the simulation run** using the following features:

- `fix ave/correlate` is used to compute the time autocorrelation of the shear stress tensor components (`pxy`, `pxz`, `pyz`).
- The trapezoidal rule is applied to each autocorrelation function using `trap(...)`.
- The result is scaled using system volume, temperature, timestep, and sampling stride.
- The three viscosity components are averaged to produce a final scalar viscosity.
- This result is printed at the end of the simulation to the LAMMPS log.

This approach avoids post-processing entirely — the viscosity is obtained automatically as part of the run.

#### Output Files

- `.log`: Includes temperature, pressure, stress tensor values, and final viscosity.
- `.profile`: Contains raw stress autocorrelation data.
- `.lammpstrj`: Optional trajectory file.

#### LAMMPS script 

```
# LAMMPS input: Create exactly 844 atoms in 10x10x10 box (rho = 0.8442)
# and run Green-Kubo viscosity calculation

# -------------------- Settings --------------------
variable x equal 10.0
variable y equal 10.0
variable z equal 10.0
variable rho equal 0.8442
variable N_target equal 844
variable n_cells equal ceil(${N_target}^(1.0/3.0))  # = 10
variable dx equal ${x}/${n_cells}
variable dy equal ${y}/${n_cells}
variable dz equal ${z}/${n_cells}

variable rc equal 4.0
variable dt equal 0.003
#variable t equal 1.0
variable p equal 400
variable s equal 5
variable d equal ${p}*${s}

# -------------------- System Initialization --------------------
units           lj
dimension       3
atom_style      atomic
boundary        p p p

lattice         sc 1.0
region          box block 0 ${x} 0 ${y} 0 ${z}
create_box      1 box

# -------------------- Atom Placement: EXACTLY 844 --------------------
variable count equal 0

label loop_i
variable i loop ${n_cells}
  label loop_j
  variable j loop ${n_cells}
    label loop_k
    variable k loop ${n_cells}

      variable xpos equal (${i}-0.5)*${dx}
      variable ypos equal (${j}-0.5)*${dy}
      variable zpos equal (${k}-0.5)*${dz}

      if "${count} < ${N_target}" then &
        "create_atoms 1 single ${xpos} ${ypos} ${zpos}" &
        "variable count equal ${count} + 1"

    next k
    jump SELF loop_k
  next j
  jump SELF loop_j
next i
jump SELF loop_i

# -------------------- Verify Atom Count --------------------
variable N equal count(all)
variable rho_actual equal ${N}/${x}/${y}/${z}
print "Created exactly ${N} atoms"
print "Final density: ${rho_actual}"

# -------------------- LJ Parameters --------------------
pair_style      lj/cut ${rc}
pair_coeff      * * 1.0 1.0
mass            * 1.0

velocity        all create ${t} 17287
timestep        ${dt}

# -------------------- Equilibration --------------------
fix             1 all nve
fix             2 all langevin ${t} ${t} 0.1 498094

log             GreenKubo_rho_${rho}_temp_${t}.log
thermo          ${d}
run             100000

velocity        all scale ${t}
unfix           2

# -------------------- Green-Kubo Viscosity --------------------
reset_timestep  0
dump            1 all custom 1000 GreenKubo_rho_${rho}_temp_${t}.lammpstrj id type x y z ix iy iz vx vy vz

variable        pxy equal pxy
variable        pxz equal pxz
variable        pyz equal pyz

fix             SS all ave/correlate ${s} ${p} ${d} &
                v_pxy v_pxz v_pyz type auto file GreenKubo_rho_${rho}_temp_${t}.profile ave running

variable        scale equal 1.0/${t}*vol*${s}*${dt}

variable        v11 equal trap(f_SS[3])*${scale}
variable        v22 equal trap(f_SS[4])*${scale}
variable        v33 equal trap(f_SS[5])*${scale}

thermo_style    custom step temp press v_pxy v_pxz v_pyz v_v11 v_v22 v_v33

run             2000000

variable        eta equal (v_v11+v_v22+v_v33)/3.0
print           "running average viscosity: ${eta}"
```


### HOOMD-blue Implementation

The HOOMD-blue implementation to run an equilibrium Green–Kubo simulation for viscosity calculation follows. Instead of in-run correlators, we record instantaneous stress components and post-process them to extract η. All system parameters (LJ units, ρ=0.8442, L=10, N=844, r_cut=4.0) match the LAMMPS setup.

#### System Setup

- Define a cubic box of side length 10 via `hoomd.Box` and load 844 particles on a simple-cubic grid into a `Snapshot`.  
- Assign type “A”, mass=1.0, and initialize velocities from a Maxwell–Boltzmann distribution at the target temperature.

#### Equilibration

- Thermalize with a Langevin thermostat (`md.methods.Langevin`) for 100 000 steps.  
- Switch to NVE by clearing the thermostat to collect natural stress fluctuations.

#### Stress Recording

- Attach `md.compute.ThermodynamicQuantities` to record `pressure_xy`, `pressure_xz`, and `pressure_yz` every 1 000 steps via `write.Table`.  
- Save a GSD trajectory for reference.

#### Actual script to run 

```python
#!/usr/bin/env python3
import argparse
import hoomd
import hoomd.md
import numpy as np

# ─── parse arguments ─────────────────────────────────────────────────────────
parser = argparse.ArgumentParser(
    description="Run SLLOD viscosity sim with variable L, rho, T, γ̇"
)
parser.add_argument("--L",           type=float, default=10,    help="box length")
parser.add_argument("--rho",         type=float, default=0.8442, help="number density")
parser.add_argument("--temperature", type=float, default=1.5,   help="target temperature")
parser.add_argument("--gamma",       type=float, default=0.1,   help="shear rate")
args = parser.parse_args()

L           = args.L
rho         = args.rho
temperature = args.temperature
gamma       = args.gamma

# ─── fixed parameters ────────────────────────────────────────────────────────
rcut   = 4.0      # LJ cutoff
dt     = 0.003    # timestep
seed   = 42       # random seed
buffer = 0.3      # neighborlist buffer


# ─── filename templates ──────────────────────────────────────────────────────
base         = f"rho_{rho}_temp_{temperature}_L_{L}_gamma_{gamma}"
init_gsd     = f"init_sllod_{base}.gsd"
shear_gsd    = f"shear_sllod_{base}.gsd"
prod_gsd     = f"production_sllod_{base}.gsd"
log_name     = f"log_{base}.txt"
log1_name   = f"log_sllod_{base}.txt"
pressure_name= f"pressure_tensor_{base}.txt"

# ─── manual SC grid with exactly 844 atoms ───────────────────────────────────
n_target = 844
n_cells = 10
dx = L / n_cells

positions = []
for i in range(n_cells):
    for j in range(n_cells):
        for k in range(n_cells):
            if len(positions) < n_target:
                x = (i + 0.5) * dx - 0.5 * L
                y = (j + 0.5) * dx - 0.5 * L
                z = (k + 0.5) * dx - 0.5 * L
                positions.append([x, y, z])

N = len(positions)
snap = hoomd.Snapshot()
snap.configuration.box = (L, L, L, 0.0, 0.0, 0.0)
snap.particles.N       = N
snap.particles.types   = ['A']
snap.particles.position[:] = np.array(positions)
snap.particles.image[:]    = np.zeros((N, 3), dtype=int)
snap.particles.typeid[:]   = np.zeros(N, dtype=int)
snap.particles.mass[:]     = np.ones(N)
snap.wrap()

snap.particles.image[:]    = np.zeros((N, 3), dtype=int)
snap.particles.mass[:]     = np.ones(N)
snap.wrap()
# ─── initialize simulation ───────────────────────────────────────────────────
device = hoomd.device.CPU()
sim    = hoomd.Simulation(device=device, seed=seed)
sim.create_state_from_snapshot(snap)

# ─── pair potential ──────────────────────────────────────────────────────────
nl = hoomd.md.nlist.Cell(buffer=buffer)
lj1 = hoomd.md.pair.LJ(nlist=nl)
lj1.params[('A','A')] = dict(epsilon=1.0, sigma=1.0)
lj1.r_cut[('A','A')]  = rcut

lj2 = hoomd.md.pair.LJ(nlist=nl)
lj2.params[('A','A')] = dict(epsilon=1.0, sigma=1.0)
lj2.r_cut[('A','A')]  = rcut

# ─── thermalize & equilibration ──────────────────────────────────────────────
sim.state.thermalize_particle_momenta(filter=hoomd.filter.All(),kT=temperature)

langevin = hoomd.md.methods.Langevin(filter=hoomd.filter.All(),kT=temperature,default_gamma=10)
integrator_eq = hoomd.md.Integrator(dt=dt,forces=[lj1],methods=[langevin])
sim.operations.integrator = integrator_eq

# write out initial lattice every 10 steps
init_writer = hoomd.write.GSD(filename=init_gsd,trigger=hoomd.trigger.Periodic(1000),dynamic=['configuration','momentum','property'])
sim.operations.writers.append(init_writer)

sim.run(10_000)
sim.operations.writers.remove(init_writer)  # clear the initial writer

# ─── shear‐equilibration (SLLOD) ─────────────────────────────────────────────
sim.state.thermalize_particle_momenta(filter=hoomd.filter.All(), kT=temperature)
sim.state.timestep = 0

mttk = hoomd.md.methods.thermostats.MTTK(kT=temperature, tau=0.1)
sllod = hoomd.md.methods.ConstantVolumeSLLOD(filter=hoomd.filter.All(),
                                             thermostat=mttk,
                                             shear_rate=gamma)
integrator_s = hoomd.md.Integrator(dt=dt,
                                   forces=[lj2],
                                   methods=[sllod])
sim.operations.integrator = integrator_s

# thermo + log table
thermo = hoomd.md.compute.ThermodynamicQuantities(filter=hoomd.filter.All())
sim.operations.computes.append(thermo)

logger = hoomd.logging.Logger(categories=['scalar'])
logger.add(sim,      quantities=['timestep'])
logger.add(thermo,   quantities=['kinetic_temperature',
                                  'kinetic_energy',
                                  'potential_energy',
                                  'pressure'])
log_file = open(log_name, 'w')
sim.operations.writers.append(hoomd.write.Table(
    trigger=hoomd.trigger.Periodic(1000),
    logger=logger,
    output=log_file,
    delimiter=' ',
    pretty=True
))

# pressure tensor dump
pt_file = open(pressure_name, 'w')
class LogPressureTensor(hoomd.custom.Action):
    def __init__(self, thermo, fh):
        self.thermo = thermo
        self.fh     = fh
    def act(self, timestep):
        t = self.thermo.pressure_tensor
        self.fh.write(f"{timestep} " + " ".join(f"{v:.6f}" for v in t) + "\n")
        self.fh.flush()

sim.operations.updaters.append(hoomd.update.CustomUpdater(
    action  = LogPressureTensor(thermo, pt_file),
    trigger = hoomd.trigger.Periodic(1000)
))

thermo1 = hoomd.md.compute.ThermoSLLOD(filter=hoomd.filter.All(), shear_rate=gamma)
sim.operations.computes.append(thermo1)

logger1 = hoomd.logging.Logger(categories=['scalar'])
logger1.add(sim,      quantities=['timestep'])
logger1.add(thermo1, quantities=['kinetic_temperature',
                                  'kinetic_energy',
                                  'potential_energy',
                                  'pressure'])
log_file1 = open(log1_name, 'w')
sim.operations.writers.append(hoomd.write.Table(
    trigger=hoomd.trigger.Periodic(1000),
    logger=logger1,
    output=log_file1,
    delimiter=' ',
    pretty=True
))

pt1_file = open(f"pressure_tensor_sllod_{base}.txt", 'w')
sim.operations.updaters.append(hoomd.update.CustomUpdater(
    action  = LogPressureTensor(thermo1, pt1_file),
    trigger = hoomd.trigger.Periodic(1000)
))

# write out shear‐equilibration trajectory
shear_gsd = hoomd.write.GSD(filename=shear_gsd,trigger=hoomd.trigger.Periodic(1000),dynamic=['configuration','momentum','property'])
sim.operations.writers.append(shear_gsd)

sim.run(500_000)
sim.operations.writers.remove(shear_gsd)  # clear the shear‐equilibration writer
# ─── production stage ────────────────────────────────────────────────────────
sim.operations.writers.append(hoomd.write.GSD(
    filename=prod_gsd,
    trigger=hoomd.trigger.Periodic(1000),
    dynamic=['configuration','momentum','property']
))

sim.run(10_000_000)
```


#### Post-Processing & Viscosity Calculation

See the [Green Kubo viscosity](#green-kubo-viscosity) section for the full details.
