# SLLOD Equations of Motion

## Introduction

The **SLLOD equations of motion** are a set of equations used in *nonequilibrium molecular dynamics* (NEMD) simulations to model the behavior of particles under shear flow. These equations extend the standard Newtonian dynamics by explicitly incorporating terms that represent the imposed shear. **SLLOD** is widely used in the study of **rheology**, **fluid dynamics**, and other areas where fluids or solids experience a velocity gradient.

### Key References
- D. J. Evans and G. P. Morriss, *Statistical Mechanics of Nonequilibrium Liquids*, 2nd ed. (Cambridge University Press, 2008).
- M. P. Allen and D. J. Tildesley, *Computer Simulation of Liquids*, 2nd ed. (Oxford University Press, 2017).

In **nonequilibrium molecular dynamics** (NEMD), we study systems that are driven out of equilibrium by external fields or constraints. 

## Shear Flow

A **shear flow** is often described by a velocity profile:

$v_x(y) = \dot{\gamma} , y$


where $\dot{\gamma}$ is the shear rate and $y$ is the coordinate perpendicular to the flow direction.

This corresponds to the **velocity gradient tensor**:



In simulations, one must also impose boundary conditions consistent with this linear velocity profile. A common approach is the **Lees-Edwards (sliding brick) boundary condition**, which shifts the periodic boundary in proportion to the shear rate.

$\frac{d\mathbf{r}_i}{dt} = \mathbf{v}_i + \dot{\gamma} , y_i , \hat{\mathbf{e}}_x$

$\frac{d\mathbf{v}_i}{dt} = \frac{\mathbf{F}i}{m_i} - \dot{\gamma} , v{i,y} , \hat{\mathbf{e}}_x$


where:
- $\mathbf{r}_i$ is the position of particle *i*.
- $\mathbf{v}_i$ is the peculiar velocity of particle *i*, i.e., velocity relative to the imposed flow.
- $y_i$ is the *y*-coordinate of particle *i*.
- $\dot{\gamma}$ is the shear rate.
- $\mathbf{F}_i$ is the net force on particle *i*.
- $m_i$ is the mass of particle *i*.
- $\hat{\mathbf{e}}_x$ is the unit vector in the *x*-direction.
- $v_{i,y}$ is the *y*-component of the peculiar velocity $\mathbf{v}_i$.

### Interpretation

- **Position update:**  
  The particle’s position changes due to both its peculiar velocity and the imposed “streaming” velocity ($\dot{\gamma} \, y_i$).
- **Velocity update:**  
  The force $\mathbf{F}_i / m_i$ accelerates the particle, while the term $-\dot{\gamma} \, v_{i,y} \, \hat{\mathbf{e}}_x$ adjusts for the shear in the flow coordinate frame.

---

## Thermostats and SLLOD

Imposing a shear flow typically generates heat (via viscous dissipation). To maintain a constant temperature, simulations often couple the SLLOD equations with a thermostat, such as **Nosé-Hoover** or **Langevin**. This adds a term involving a thermostat variable $\zeta$:



The extra $-\zeta \, \mathbf{v}_i$ term acts like a friction (or driving) term that is adjusted dynamically to keep the kinetic energy (temperature) near the desired value.

---

## Practical Considerations

1. **Choice of Shear Direction**  
   - Shear can be imposed in any direction, as long as you define the velocity gradient tensor consistently.

2. **Boundary Conditions**  
   - **Sheared Periodic**: A tilting of the simulation box to reflect the cumulative shear strain.

3. **Simulation Box Deformation**  
   - Some methods keep a fixed box but adjust velocities. Others physically tilt or deform the simulation box in time.



## Summary

The **SLLOD equations of motion** are fundamental for simulating nonequilibrium systems under shear. They embed the shear flow field into the dynamics, allowing for detailed exploration of **transport properties**, **rheological behavior**, and **structural changes** under deformation.  

By combining SLLOD with **Lees-Edwards boundary conditions** and a **thermostat**, one can simulate realistic shear flows at constant temperature and investigate viscosity, normal stresses, and other key physical quantities.

---


