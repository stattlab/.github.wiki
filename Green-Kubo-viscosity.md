# Green Kubo viscosity

## 1. Why use Green–Kubo in equilibrium simulations  
In an equilibrium molecular-dynamics run, transport coefficients (like viscosity) can be obtained from spontaneous thermal fluctuations rather than by driving a non-equilibrium flow. The Green–Kubo relation for shear viscosity η is given by  
$$\eta = \frac{V}{k_{B}T}
       \int_{0}^{\infty}
       \langle P_{xy}(0)\,P_{xy}(t)\rangle dt$$

where:  
- **V** is the system volume  
- **T** the temperature (with $$\(k_{B}T\)$$ in reduced units)  
- **Pₓᵧ** the off-diagonal pressure (stress) tensor component  

**Key steps**  
1. **Record** the shear-stress components at regular time intervals during a long equilibrium trajectory.  
2. **Compute** the autocorrelation function (ACF) of each shear component,  
   $$\[C_{xy}(t_k) = \langle P_{xy}(0)\,P_{xy}(t_k)\rangle,\]$$
   sampled up to a maximum lag $$\(t_{\max}\)$$.  
3. **Numerically integrate** the ACF over time (e.g. via trapezoidal rule) to approximate the infinite-time integral.  
4. **Scale** by $$\(V/k_{B}T\)$$ and average over the three independent shear components (xy, xz, yz) to give the final η.

---


The Green-Kubo method is implemented here in both **LAMMPS** and **HOOMD-blue**, with matching system parameters to enable direct comparison.

---

## 2. LAMMPS Implementation

The LAMMPS implementation takes advantage of built-in correlation and integration commands to compute viscosity during the simulation.

## 2.1. System Setup

- The simulation box is a 10 × 10 × 10 cube (in reduced LJ units), yielding a density of ρ = 0.8442.
- A total of 844 atoms are placed manually on a simple cubic grid using nested loops.
- Lennard-Jones interactions are used with a cutoff of 4.0.
- Initial velocities are drawn from a Maxwell-Boltzmann distribution at the target temperature.

## 2.2. Equilibration

The system is equilibrated using a combination of NVE integration and Langevin thermostatting. After thermalization, velocities are rescaled and the Langevin thermostat is removed to avoid interference with equilibrium fluctuations.

## 2.3. Viscosity Evaluation

Viscosity is computed **during the simulation run** using the following features:

- `fix ave/correlate` is used to compute the time autocorrelation of the shear stress tensor components (`pxy`, `pxz`, `pyz`).
- The trapezoidal rule is applied to each autocorrelation function using `trap(...)`.
- The result is scaled using system volume, temperature, timestep, and sampling stride.
- The three viscosity components are averaged to produce a final scalar viscosity.
- This result is printed at the end of the simulation to the LAMMPS log.

This approach avoids post-processing entirely — the viscosity is obtained automatically as part of the run.

## 2.4. Output Files

- `.log`: Includes temperature, pressure, stress tensor values, and final viscosity.
- `.profile`: Contains raw stress autocorrelation data.
- `.lammpstrj`: Optional trajectory file.

## 2.5. LAMMPS script 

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


## 3. HOOMD-blue Implementation

The HOOMD-blue implementation to run an equilibrium Green–Kubo simulation for viscosity calculation follows. Instead of in-run correlators, we record instantaneous stress components and post-process them to extract η. All system parameters (LJ units, ρ=0.8442, L=10, N=844, r_cut=4.0) match the LAMMPS setup.

## 3.1. System Setup

- Define a cubic box of side length 10 via `hoomd.Box` and load 844 particles on a simple-cubic grid into a `Snapshot`.  
- Assign type “A”, mass=1.0, and initialize velocities from a Maxwell–Boltzmann distribution at the target temperature.

## 3.2. Equilibration

- Thermalize with a Langevin thermostat (`md.methods.Langevin`) for 100 000 steps.  
- Switch to NVE by clearing the thermostat to collect natural stress fluctuations.

## 3.3. Stress Recording

- Attach `md.compute.ThermodynamicQuantities` to record `pressure_xy`, `pressure_xz`, and `pressure_yz` every 1 000 steps via `write.Table`.  
- Save a GSD trajectory for reference.

## 3.4. Actual script to run 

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

## 4. What HOOMD must log for Green–Kubo viscosity  
To apply the above procedure in HOOMD-blue, your simulation must write out at regular intervals:  
- **Simulation timestep** (integer step index)  
- **All six unique pressure-tensor components**:  
  - Normal components: `Pxx`, `Pyy`, `Pzz`  
  - Shear components:  `Pxy`, `Pxz`, `Pyz`  
- **Box dimensions** (or volume) and coupling parameters:  
  - Box lengths `Lx`, `Ly`, `Lz` (for volume $$\(V=L_xL_yL_z\)$$)  
  - Temperature `T` (to compute $$\(k_{B}T\)$$)  

Typically one uses a HOOMD logger block such as:  
```python
tensor_log = open('pressure_tensor.txt','w')
class LogPressureTensor(hoomd.custom.Action):
    def __init__(self, thermo, fh):
        self.thermo = thermo
        self.fh     = fh
    def act(self, timestep):
        t = self.thermo.pressure_tensor
        self.fh.write(f"{timestep} " + " ".join(f"{v:.6f}" for v in t) + "\n")
        self.fh.flush()

sim.operations.updaters.append(hoomd.update.CustomUpdater(action  = LogPressureTensor(thermo_props, tensor_log),trigger = hoomd.trigger.Periodic(5)))
```
---

## 4. Script for Green Kubo viscosity from HOOMD equilibrium simulation : 

```python
#!/usr/bin/env python3
import numpy as np
import matplotlib.pyplot as plt
import argparse

# arguments
parser = argparse.ArgumentParser(description="Compute GK viscosity from HOOMD pressure tensor data.")
parser.add_argument("--min-steps", type=int, default=None,
                    help="Analyze data starting from this simulation step (exclude earlier steps).")
parser.add_argument("--max-steps", type=int, default=None,
                    help="Analyze data up to this simulation step (exclude later steps).")
args = parser.parse_args()


data_file = "pressure_tensor.txt"   # file storing pressure tensor data
p  = 400         # number of correlation points
s  = 5          # sample interval (in MD timesteps)
dt = 0.01        # MD integration timestep (LJ time units)

kT = 2.0         # single parameter: k_B * T = 2.0 (LJ units)
Lx = 13.03       # box length
Ly = 13.03       # box length
Lz = 13.03       # box length

# load data
data   = np.loadtxt(data_file)
steps  = data[:, 0].astype(int)
Pxx    = data[:, 1]
Pxy    = data[:, 2]
Pxz    = data[:, 3]
Pyy    = data[:, 4]
Pyz    = data[:, 5]
Pzz    = data[:, 6]

# optional : confine measurement to a certain range of steps
valid = np.ones(len(steps), dtype=bool)
if args.min_steps is not None:
    valid &= (steps >= args.min_steps)
if args.max_steps is not None:
    valid &= (steps <= args.max_steps)

steps = steps[valid]
Pxx   = Pxx[valid]
Pxy   = Pxy[valid]
Pxz   = Pxz[valid]
Pyy   = Pyy[valid]
Pyz   = Pyz[valid]
Pzz   = Pzz[valid]

min_step = steps[0]
max_step = steps[-1]
wanted_steps = np.arange(min_step, max_step+1, s)

step_to_index = {st: i for i, st in enumerate(steps)}

sampled_pxy = []
sampled_pxz = []
sampled_pyz = []

for st in wanted_steps:
    if st in step_to_index:
        i = step_to_index[st]
        sampled_pxy.append(Pxy[i])
        sampled_pxz.append(Pxz[i])
        sampled_pyz.append(Pyz[i])

sampled_pxy = np.array(sampled_pxy)
sampled_pxz = np.array(sampled_pxz)
sampled_pyz = np.array(sampled_pyz)
N = len(sampled_pxy)

sampled_pxy -= sampled_pxy.mean()
sampled_pxz -= sampled_pxz.mean()
sampled_pyz -= sampled_pyz.mean()

# compute time correlations
def time_correlation(signal, pmax):
    n = len(signal)
    C = np.zeros(pmax, dtype=float)
    for k in range(pmax):
        if k >= n:
            break
        vals = signal[0 : (n-k)] * signal[k : n]
        C[k] = np.mean(vals)
    return C

Cxy = time_correlation(sampled_pxy, p)
Cxz = time_correlation(sampled_pxz, p)
Cyz = time_correlation(sampled_pyz, p)

# numerical integration (trapezoid), scale by V/kT
def trapezoid_integration(corr):
    delta_t = s * dt
    return np.trapz(corr, dx=delta_t)

# plot the stress autocorrelation functions to verify decay
time_corr = np.arange(len(Cxy)) * s * dt

plt.figure(figsize=(6,4))
plt.plot(time_corr, Cxy, label='Cxy(τ)')
plt.plot(time_corr, Cxz, label='Cxz(τ)')
plt.plot(time_corr, Cyz, label='Cyz(τ)')
plt.xlabel('Time lag τ (LJ units)')
plt.ylabel('Autocorrelation ⟨P(0)P(τ)⟩')
plt.title('Shear‐stress autocorrelation')
plt.legend()
plt.tight_layout()
plt.savefig('stress_acf.png', dpi=300)
# plt.show()   # if you prefer an interactive window



V = Lx * Ly * Lz

int_xy = trapezoid_integration(Cxy)
int_xz = trapezoid_integration(Cxz)
int_yz = trapezoid_integration(Cyz)

scale = V / kT

eta_xy = scale * int_xy
eta_xz = scale * int_xz
eta_yz = scale * int_yz
eta    = (eta_xy + eta_xz + eta_yz) / 3.0

# print results
time_window = p * s * dt
print(f"  p={p}, s={s}, dt={dt} => correlation time window = {time_window:.2f}")
print(f"  # valid samples = {N}")
print(f"  Shear integrals (xy, xz, yz): {eta_xy:.6f}, {eta_xz:.6f}, {eta_yz:.6f}")
print(f"  Average viscosity eta = {eta:.6f} (LJ units)")

# plot cummulative histogram    
def partial_trapz(y, dx):
    n = len(y)
    Y = np.zeros(n, dtype=float)
    area = 0.0
    for i in range(1, n):
        area_segment = 0.5 * (y[i] + y[i-1]) * dx
        area += area_segment
        Y[i] = area
    return Y

delta_t = s * dt
part_xy = partial_trapz(Cxy, delta_t)
part_xz = partial_trapz(Cxz, delta_t)
part_yz = partial_trapz(Cyz, delta_t)

visc_xy = scale * part_xy
visc_xz = scale * part_xz
visc_yz = scale * part_yz
visc_avg = (visc_xy + visc_xz + visc_yz) / 3.0

time_array = np.arange(p) * delta_t

plt.figure(figsize=(6, 4))
plt.plot(time_array, visc_xy, label='η_xy(t)')
plt.plot(time_array, visc_xz, label='η_xz(t)')
plt.plot(time_array, visc_yz, label='η_yz(t)')
plt.plot(time_array, visc_avg, 'k--', label='Average')

plt.xlabel('Time lag (LJ units)')
plt.ylabel('Cumulative viscosity (LJ units)')
plt.title('Green–Kubo Running Integral')
plt.legend()
plt.tight_layout()
plt.savefig('viscosity_gk_trap_calc_3.png', dpi=300)
```
---

## 6. Other common methods for viscosity estimation

1. **SLLOD Non-equilibrium Molecular Dynamics (NEMD)**  
   In SLLOD NEMD, a constant shear rate $$\(\dot\gamma\)$$ is imposed and the system evolves under the SLLOD equations of motion together with Lees–Edwards boundary conditions:
   - **Measuring shear stress**  
     At steady state, the ensemble-average off-diagonal stress $$\(\langle P_{xy}\rangle\)$$ is recorded.
   - **Viscosity calculation**  
$$\eta(\dot\gamma) = -\frac{\langle P_{xy}\rangle}{\dot\gamma}$$  


2) Reverse perturbation simulations
Take a look at page: https://github.com/stattlab/.github/wiki/Reverse-Perturbation

 ---


## 7. Useful references

- [Phys. Rev. B **37**, 5677 (1988)](https://doi.org/10.1103/PhysRevB.37.5677)  
- [J. Chem. Phys. **116**, 6058 (2002)](https://doi.org/10.1063/1.1421362)  