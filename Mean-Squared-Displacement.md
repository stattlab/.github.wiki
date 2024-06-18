###### Mean Squared displacement  

Mean Squared Displacement (MSD) is a measure to describe the extent of the random motion of particles in a system.
It quantifies how far, on average, a particle moves from its original position over a given period of time Δt. MSD is particularly useful in the study of diffusion, Brownian motion, and other stochastic processes.
The calculation of mean squared displacement is also essential in defining the relaxation time for processes, such as polymer chain relaxation in a melt.

Usually, there are 3 quantities related with MSD that are useful to calculate : 
1) The mean squared displacement of individual particles
2) The mean squared displacement of the center of mass individual chains
3) The mean squared displacement of the center of mass of the system

Some calculations involve the MSD of innermost monomers, or monomers closer to the ends of chains ( which exhibit higher mobility in general)

Calculation and plotting of mean squared displacement with the freud
package - faster and more reliable code incuding unwrapping of
trajectories:



The code that identifies the linear bonded sub-sections that make up a
chain can be found here.

##### References

- Kremer, Kurt, and Gary S. Grest. "Dynamics of entangled linear polymer melts: A molecular‐dynamics simulation." The Journal of Chemical Physics 92.8 (1990): 5057-5086. [doi/10.1063/1.458541](https://doi.org/10.1063/1.458541 )
