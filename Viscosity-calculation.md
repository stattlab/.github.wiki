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


