## Oh No! The simulation keeps exploding immediately after I initialize the system!

Here is some insight in ways to prevent this explosion.

### 1.  FIRE + Displacement Capped Integrator

FIRE is a method which minimizes the energy. This means that it can remove the high energy configurations of a simulation much faster. It is one of many methods you can use, HOOMD just has it implemented which is why we use it. The displacement capped prevents any large moves.

    fire = hoomd.md.minimize.FIRE(dt=dt,forces = [],
                        force_tol=1e-2,
                        angmom_tol=1e-2,
                        energy_tol=1e-7)
    fire.methods.append(hoomd.md.methods.DisplacementCapped(filter,maximum_displacement=.005))

    lj = #initialize your LJ potentials here

    fire.forces = [lj,bond_harmonic,angle_forces] # I like to include my bonds here so nothing crazy happens, but I don't know if it is needed`
    sim.operations.integrator = fire
    sim.run(1e3) # or 1e4 depends on what works

Now. Sometimes, your potential is too steep and this does not fix the issue. Before you spend time trying to fix your initialization condition, try the following step

### 2.  FIRE with Soft Potentials + Displacement Capped Integrator

Here, just replace your LJ potential with a softer DPD potential. You can start with this way too.

    fire = hoomd.md.minimize.FIRE(dt=dt,forces = [],
                        force_tol=1e-2,
                        angmom_tol=1e-2,
                        energy_tol=1e-7)
    fire.methods.append(hoomd.md.methods.DisplacementCapped(filter,maximum_displacement=.005))
    dpd = hoomd.md.pair.DPD(nlist = hoomd.md.nlist.Cell(buffer = .4),kT = 2.4,default_r_cut=.6)
    dpd.params[(frame.particles.types,frame.particles.types)] = dict(A=20, gamma=4.5) #modify A to make the particles more repulsive
    fire.forces = [dpd,bond_harmonic,angle_forces]
    sim.operations.integrator = fire
    sim.run(1e3) #or 1e4 or whatever

### Note:
If you use the 
```python
while not fire.converged:
    sim.run(100)
```
method for relaxing your high-energy configuration, note that the fire.converged property does not get re-evaluated if you change anything about the object, such as its force parameters. If you want to iteratively use FIRE minimization, you'll have to re-initialize the object each time.

### Check:
- Are your masses appropriate?
- Do you change your timestep suddenly?