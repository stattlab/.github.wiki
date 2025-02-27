# SLLOD Equations of Motion

*Last updated: February 27, 2025*

## Introduction

The **SLLOD equations of motion** are a set of equations used in *nonequilibrium molecular dynamics* (NEMD) simulations to model the behavior of particles under shear flow. These equations extend the standard Newtonian (or Hamiltonian) dynamics by explicitly incorporating terms that represent the imposed shear. **SLLOD** is widely used in the study of **rheology**, **fluid dynamics**, and other areas where fluids or solids experience a velocity gradient.

### Key References
- D. J. Evans and G. P. Morriss, *Statistical Mechanics of Nonequilibrium Liquids*, 2nd ed. (Cambridge University Press, 2008).
- M. P. Allen and D. J. Tildesley, *Computer Simulation of Liquids*, 2nd ed. (Oxford University Press, 2017).

---

## Nonequilibrium Molecular Dynamics (NEMD)

In **nonequilibrium molecular dynamics** (NEMD), we study systems that are driven out of equilibrium by external fields or constraints. Traditional equilibrium molecular dynamics explores the microstates of a system at equilibrium, but many real-world processes involve flow, gradients, and external forces. NEMD simulations enable us to investigate:

- **Transport properties:** viscosity, thermal conductivity, diffusion coefficients  
- **Response to applied fields:** shear flow, electric fields, pressure gradients  
- **Rheological behavior:** stress-strain relationships under shear  

---

## Shear Flow

A **shear flow** is often described by a velocity profile:

$v_x(y) = \dot{\gamma} , y$


where `\dot{\gamma}` is the shear rate and `y` is the coordinate perpendicular to the flow direction.

This corresponds to the **velocity gradient tensor**:

$\nabla \mathbf{v} = \begin{pmatrix} 0 & \dot{\gamma} & 0 \ 0 & 0 & 0 \ 0 & 0 & 0 \end{pmatrix}$



In simulations, one must also impose boundary conditions consistent with this linear velocity profile. A common approach is the **Lees-Edwards (sliding brick) boundary condition**, which shifts the periodic boundary in proportion to the shear rate.

$\frac{d\mathbf{r}_i}{dt} = \mathbf{v}_i + \dot{\gamma} , y_i , \hat{\mathbf{e}}_x$

$\frac{d\mathbf{v}_i}{dt} = \frac{\mathbf{F}i}{m_i} - \dot{\gamma} , v{i,y} , \hat{\mathbf{e}}_x$


where:
- `\mathbf{r}_i` is the position of particle *i*.
- `\mathbf{v}_i` is the peculiar velocity of particle *i*, i.e., velocity relative to the imposed flow.
- `y_i` is the *y*-coordinate of particle *i*.
- `\dot{\gamma}` is the shear rate.
- `\mathbf{F}_i` is the net force on particle *i*.
- `m_i` is the mass of particle *i*.
- `\hat{\mathbf{e}}_x` is the unit vector in the *x*-direction.
- `v_{i,y}` is the *y*-component of the peculiar velocity `\mathbf{v}_i`.

### Interpretation

- **Position update:**  
  The particle’s position changes due to both its peculiar velocity and the imposed “streaming” velocity (`\dot{\gamma} \, y_i`).
- **Velocity update:**  
  The force `\mathbf{F}_i / m_i` accelerates the particle, while the term `-\dot{\gamma} \, v_{i,y} \, \hat{\mathbf{e}}_x` adjusts for the shear in the flow coordinate frame.

---

## Thermostats and SLLOD

Imposing a shear flow typically generates heat (via viscous dissipation). To maintain a constant temperature, simulations often couple the SLLOD equations with a thermostat, such as **Nosé-Hoover**. This adds a term involving a thermostat variable `\zeta`:

