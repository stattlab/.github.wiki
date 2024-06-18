
***
###### Mean Squared displacement  

Mean Squared Displacement (MSD) is a measure to describe the extent of the random motion of particles in a system.
It quantifies how far, on average, a particle moves from its original position over a given period of time Δt. MSD is particularly useful in the study of diffusion, Brownian motion, and other stochastic processes.
The calculation of mean squared displacement is also essential in defining the relaxation time for processes, such as polymer chain relaxation in a melt.

<img width="234" alt="Screenshot 2024-06-18 at 14 29 38" src="https://github.com/stattlab/.github/assets/130336272/b9635ce7-2e1b-4710-86cb-4fd042949056">

The brackets denote averaging over the trajectory of the simulation.

Usually, there are 3 quantities related with MSD that are useful to calculate : 
1) The mean squared displacement of individual particles
2) The mean squared displacement of the center of mass individual chains
3) The mean squared displacement of the center of mass of the system

Some calculations involve the MSD of innermost monomers, or monomers closer to the ends of chains ( which exhibit higher mobility in general)

Calculation and plotting of mean squared displacement with the freud
package - faster and more reliable code incuding unwrapping of
trajectories:


#######
 
     import freud
     import matplotlib.pyplot as plt
     import numpy as np
     import gsd, gsd.hoomd
     import argparse


     fig = plt.figure()
     ax = plt.axes()

     parser = argparse.ArgumentParser(description='Msd calculation for a gsd file.')
     parser.add_argument('-i', '--input', type=str, default='per.gsd', help='Input GSD file')
     parser.add_argument('-m', '--msd_output', type=str, default='freud_msd.txt', help='Output file for msd vs. timestep')
     args = parser.parse_args()

     input_file = args.input
     output_file = args.msd_output

     trajectory = gsd.hoomd.open(input_file,'r')
     nparticles = len(trajectory[0].particles.position)
     nframes = len(trajectory)
     positions = np.zeros(shape=(nframes,nparticles,3))
     images =  np.zeros(shape=(nframes,nparticles,3))

     all_unwrapped_positions = []
     all_unwrapped_coms = []
     all_unwrapped_coms_particles = []
     times = []

     box  = trajectory[0].configuration.box[0:3]
     bonds =trajectory[0].bonds.group
     polymer_delimiters = bonds[np.where((bonds[:-1,1]-bonds[1:,0])!=0)[0]+1][:,0]
     time0 = trajectory[0].configuration.step

     for frame in trajectory[10:]:

          unwrapped_positions = frame.particles.position + frame.particles.image*box
          unwrapped_positions = unwrapped_positions - np.mean(unwrapped_positions,axis=0)
          all_unwrapped_positions.append(unwrapped_positions)
          polymers = np.split(unwrapped_positions,polymer_delimiters)
          unwrapped_coms = []

          for p in polymers:
               com = np.mean(p,axis=0)
               unwrapped_coms.append(com)

          unwrapped_coms_tiled = np.repeat(unwrapped_coms,len(p),axis=0)
          all_unwrapped_coms_particles.append(unwrapped_positions-unwrapped_coms_tiled)

          all_unwrapped_coms.append(unwrapped_coms)
          times.append(frame.configuration.step-time0)

     all_unwrapped_positions = np.array(all_unwrapped_positions)  
     all_unwrapped_coms = np.array(all_unwrapped_coms)            
     all_unwrapped_coms_particles = np.array(all_unwrapped_coms_particles)  


     nframes= len(trajectory)
     msd_calculator = freud.msd.MSD(mode='window')
     msd_calculator.compute(all_unwrapped_positions)
     result = msd_calculator.particle_msd
     msd1 = np.nanmean(result,axis=1)

     polymer_middles = np.array(polymer_delimiters-polymer_delimiters[0]/2.).astype(int)
     msd1_middle = np.nanmean(result[:,polymer_middles],axis=1)
     msd1_ends = np.nanmean(result[:,polymer_delimiters],axis=1)


     msd_calculator.compute(all_unwrapped_coms_particles)
     result = msd_calculator.particle_msd
     msd2 = np.nanmean(result,axis=1)

     msd_calculator.compute(all_unwrapped_coms)
     result = msd_calculator.particle_msd
     msd3 = np.nanmean(result,axis=1)

     timestep = 0.02 # this needs to be the actual time between frames
     period =10000
     lagtimes = np.arange(len(msd1))*period*timestep 


     msd1[0]=0
     msd2[0]=0
     msd3[0]=0
     msd1_middle[0]=0
     msd1_ends[0]=0

     msd1 = msd1[1:]
     msd2 = msd2[1:]
     msd3 = msd3[1:]
     msd1_ends = msd1_ends[1:]
     msd1_middle = msd1_middle[1:]
     lagtimes = lagtimes[1:]

     np.savetxt(output_file, np.c_[lagtimes ,msd1 ,msd2 ,msd3 , msd1_middle, msd1_ends])
     ax.plot(lagtimes, msd1, label ='msd1')
     ax.plot(lagtimes, msd2, label ='msd2')
     ax.plot(lagtimes, msd3, label='msd3')

     ax.plot(lagtimes, msd1_middle, label='middle')
     ax.plot(lagtimes, msd1_ends, label='ends')
     ax.legend()


     ax.set_yscale('log')
     ax.set_xscale('log')

     plt.show()

The MSD plots are always drawn on logarithmic axes. For reference MSD behavior of a polymer melt, take a look at the reference publication below by Kremer & Grest.
The scaling behavior are also presented for entangled and unentangled melts.

##### References

- Kremer, Kurt, and Gary S. Grest. "Dynamics of entangled linear polymer melts: A molecular‐dynamics simulation." The Journal of Chemical Physics 92.8 (1990): 5057-5086. [doi/10.1063/1.458541](https://doi.org/10.1063/1.458541 )

