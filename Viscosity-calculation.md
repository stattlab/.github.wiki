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
