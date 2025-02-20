Diffusion coefficient calculation:

In order to calculate Diffusion coefficients from simulations of polymer solutions or melts, it is advisable to get 5 replicas of the simulation for better statistics.
Diffusion coefficients in general are derived from the derivative of mean squared displacement, by fitting a line in a region with plateau for D(t)
1. Run Simulation and measure mean squared displacement : code - For best accuracy, reccomended to run 4-5 replicas to get mean values of D(t).
2. Calculate Rg^2 for each replica. Calculate average Rg^2, then use its square root to find values of Rg. Calculation of errors like standard error and standard deviation suggested.
3. Calculate from msd data the gradient of msd with respect to time.
4. Average the D(t) data accross the 5 replicas.
5. Plot mean D(t) with confidence bands.
6. From plot in step 5, mark areas with standard deviation less than 5 %.
7. In this region, with stdev less than 5 %, observe D(t).
8. Find regions with relatively steady value of D(t) to use for fitting - initial subdiffusive region should be exluded, as well as data from later times. As simulation runs for more steps, statistics become better with averaging at the first steps. One example in polymer solutions for timescales is this : Simulation with dt = 0.005 run for 200000000 - we used for fitting times up to 0.3e6 & 0.5e6, excluding a large part of data from the simulation.
9. After fitting you can also calculate standard deviation and/or calculate D(t) in 2 regions and cross-validate that the D(t) values are similar.