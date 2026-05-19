https://lammpstube.com/2023/07/01/thermostat-in-molecular-dynamics-simulation/

## HOOMD-Blue Nosé-Hoover Thermostat

The Nosé-Hoover thermostat is one of the most common thermostats used to give a simulation the correct temperature distribution. It is implemented as one of the thermostats in HOOMD-Blue, but this implementation can give incorrect temperatures.

### Key Reference
 - S.G. Itoh, T. Morishita, and H. Okumura, *Decomposition-order effects of time integrator on ensemble averages for the Nosé-Hoover thermostat*, (J. Chem Phys. 2013)

Thermostats can be impacted by the integration scheme that they employ, meaning what order the position updates, velocity updates, velocity rescales, and thermostat updates take place. The reference above lays out six different possible orderings of these steps, and while HOOMD-Blue does not use any of them exactly, its form is similar to their first one, most importantly having the thermostat update in the middle of a timestep. As the reference shows through equations 38-51, this integration scheme means that the temperature distribution is correct in the middle of a timestep but will show deviations by the time it is recorded at the end of the timestep. Specifically, this deviation will have the form:

$\langle T \rangle - T_0 = \frac{-(\Delta t)^2}{4gk_B}[\frac{1}{Q}\langle (gk_B(\delta T))^2 \rangle+\langle \Sigma\frac{F_i^2}{m_i} \rangle]$

where:
 - $\langle T \rangle$ is the measured temperature
 - $T_0$ is the set point temperature
 - $\Delta t$ is the timestep of the simulation
 - $F_i$ are the forces on particle $i$
 - $m_i$ is the mass of particle $i$

### Interpretation
The average measured temperature of the simulation will show a negative deviation from the set point temperature. This deviation will increase in magnitude either as the timestep increases, or the magnitude of total forces in the system increase.

### Practical Considerations
If you plan to use the Nosé-Hoover thermostat in HOOMD-Blue, consider whether this temperature deviation will affect the results you want to acquire, especially if your system has a large timestep or strong forces. If this will affect your results, consider using another thermostat, like Langevin or Bussi (called V-rescale in other simulation programs).