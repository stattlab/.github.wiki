<html><head></head><body><h1>Multi‑Particle Collision Dynamics (MPCD)</h1>
<h2>1&nbsp;&nbsp;Overview</h2>
<p>MPCD—also known as Stochastic Rotation Dynamics (SRD)—is a mesoscopic, particle‑based technique for simulating Newtonian and complex fluids at hydrodynamic time‑ and length‑scales that are inaccessible to conventional molecular dynamics (MD).</p>
<ul>
<li>
<p><strong>Solvent representation.</strong> The fluid is replaced by point‑like <em>MPCD particles</em> that interact only through coarse‑grained collision rules, so that individually they behave almost as an <em>ideal gas</em> while collectively reproducing Navier–Stokes hydrodynamics.</p>
</li>
<li>
<p><strong>Hybrid simulations.</strong> MPCD is frequently coupled to fully‑resolved MD particles (e.g. polymers, colloids, membranes) to supply hydrodynamic interactions without the cost of atomistic solvent.</p>
</li>
</ul>
<hr>
<h2>2&nbsp;&nbsp;Single‑Time‑Step Algorithm</h2>

Steps 
1.  Streaming - Free ballistic propagation for a fixed interval Δtc.
2.  Collision - Particles are sorted into cubic cells of side a. In each cell the relative velocities are rotated by angle α about a random axis and shifted back. Momentum and energy are conserved (unless a thermostat is applied).   
3. Sorting 

<hr>
<h2>3&nbsp;&nbsp;Coupling to Embedded MD Particles</h2>
<ol>
<li>
<p><strong>Mass matching.</strong> Give every MD bead a mass equal to the density of the solvent: This conserves momentum and avoids spurious density waves.</p>
</li>
<li>
<p><strong>Collisions.</strong> During the MPCD collision step, treat MD beads as <em>stationary collision partners</em> inside the affected cell, exchanging momentum with solvent particles.</p>

</ol>
<hr>
<h2>4&nbsp;&nbsp;Boundary Conditions &amp; External Fields</h2>
<ul>
<li>
<p><strong>Bounce‑back streaming</strong> → no‑slip at solid walls.</p>
</li>
<li>
<p><strong>Specular reflection</strong> → slip boundaries.</p>
</li>
<li>
<p><strong>Virtual particles</strong> added inside walls equalize momentum flux and maintain temperature.</p>
</li>
<li>
<p><strong>Body forces</strong> (e.g. constant acceleration) applied during streaming drive pressure‑ or gravity‑driven flows.</p>
</li>
</ul>
<hr>


## 5&nbsp;&nbsp;Typical Parameter Choices (reduced units)
| Symbol | Meaning | Common values |
|--------|---------|---------------|
| *a* | Cell size | 1.0 (sets length scale) |
| α | Rotation angle (SRD) | 130° (≈2.27 rad) |
| *m* | Particle mass | 1.0 |
| *ρ* | Density | 5.0 |

**Rule of thumb.** Keep the mean free path λ = √(k<sub>B</sub>T/m) Δt<sub>c</sub> ≲ 0.25 a to stay in the hydrodynamic regime.

---

## 6  Example Python Code

The snippet below assumes you’ve already set up any MD particles and box geometry upstream in your script, and shows how to swap in the MPCD integrator (streaming + collision) alongside your usual bonded and nonbonded forces.

```python
# === MPCD Configuration ===
mpcd_stream = hoomd.mpcd.stream.Bulk(period=20)
#   └─ defines the streaming step (free particle propagation) every 20 timesteps

mpcd_collide = hoomd.mpcd.collide.StochasticRotationDynamics(
    period=20,
    angle=130,
    kT=kT,
    embedded_particles=hoomd.filter.All()
)
#   └─ performs the SRD collision: rotates relative velocities by 130° in each cell,
#      conserving momentum/energy, also every 20 steps

# Treat embedded MD particles as collision partners in a ConstantVolume integrator
solute_method = hoomd.md.methods.ConstantVolume(
    filter=mpcd_collide.embedded_particles
)
#   └─ wraps your MD beads into a standard constant-volume integrator,
#      so they exchange momentum with the MPCD solvent during collisions

mpcd_integrator = hoomd.mpcd.Integrator(
    dt=0.005,                       # time step for both streaming & collision steps
    methods=[solute_method],        # apply the MD‐coupling method to your embedded beads
    streaming_method=mpcd_stream,   # use the Bulk streaming object defined above
    collision_method=mpcd_collide,  # use the SRD collision object defined above
    mpcd_particle_sorter=hoomd.mpcd.tune.ParticleSorter(trigger=20 * 20)
)
#   └─ coordinates the MPCD streaming+collision cycle every dt,

# === Polymer interaction potentials ===
polymer_nlist = hoomd.md.nlist.Tree(buffer=0.4)
polymer_lj = hoomd.md.pair.LJ(nlist=polymer_nlist)
polymer_lj.params[('A', 'A')] = dict(epsilon=1.0, sigma=1.0)
polymer_lj.r_cut[('A', 'A')]    = 2**(1/6)

polymer_fenewca = hoomd.md.bond.FENEWCA()
polymer_fenewca.params['A'] = dict(
    k=30.0, r0=1.5,
    epsilon=1.0, sigma=1.0,
    delta=0.0
)

# Attach integrator and forces to the simulation
simulation.operations.integrator = mpcd_integrator
mpcd_integrator.forces.append(polymer_lj)
mpcd_integrator.forces.append(polymer_fenewca)

# === Periodic GSD Writer for Output ===
gsd_writer = hoomd.write.GSD(
    trigger=hoomd.trigger.Periodic(20000),
    mode='wb',
    dynamic=['property', 'momentum'],
    filename=output_gsd_file
)
simulation.operations.writers.append(gsd_writer)

# === Run the Simulation ===
simulation.run(200000000)
```

---

## 7  Saving MPCD Snapshots

### Custom GSD Writer for MPCD Particles

```python
class MPCDGSDWriter(hoomd.custom.Action):
    """
    Writes a single GSD frame (box + MPCD particle data) at the triggered timestep.
    """
    def __init__(self, filename, simulation):
        self.filename = filename
        self.simulation = simulation

    def act(self, timestep):
        snap = self.simulation.state.get_snapshot()
        if snap.communicator.rank == 0:
            gsd_frame = gsd.hoomd.Frame()
            gsd_frame.configuration.step = timestep
            box = snap.configuration.box
            # copy box geometry
            gsd_frame.configuration.box = [box[0], box[1], box[2], 0, 0, 0]
            # number of MPCD particles
            N = snap.mpcd.N
            gsd_frame.particles.N = N
            gsd_frame.particles.types = ["A"]                   # your MPCD type
            gsd_frame.particles.typeid = numpy.zeros(N, dtype=numpy.uint32)
            gsd_frame.particles.position = snap.mpcd.position[:]  # positions
            gsd_frame.particles.velocity = snap.mpcd.velocity[:]  # velocities
            with gsd.hoomd.open(self.filename, mode="a") as f:
                f.append(gsd_frame)
```

And how to attach it on the simulation : 

``` python 
# Set up MPCDGSDWriter to record MPCD snapshots – add this after your integrator
mpcd_writer = MPCDGSDWriter("mpcd_snapshot.gsd", sim)
sim.operations.writers.append(
    hoomd.write.CustomWriter(
        action=mpcd_writer,
        trigger=hoomd.trigger.Periodic(10_000)
    )
)
```

## 8  Use AZPlugins Flow Profiler (example form an expansion_contraction channel)
```python

# vx(y) at contraction (split by x PBC)
flow_contraction_1 = hoomd.azplugins.compute.CartesianVelocityFieldCompute(
    num_bins=[1, num_bins_contraction, 0],
    lower_bounds=[-0.5 * Lx, -H_c, 0],
    upper_bounds=[-0.5 * (Lx - bin_size), H_c, 0],
    include_mpcd_particles=True,
)
flow_contraction_2 = hoomd.azplugins.compute.CartesianVelocityFieldCompute(
    num_bins=[1, num_bins_contraction, 0],
    lower_bounds=[0.5 * (Lx - bin_size), -H_c, 0],
    upper_bounds=[0.5 * Lx, H_c, 0],
    include_mpcd_particles=True,
)


# register computes & writer
sim.operations.computes.extend([flow_contraction_1, flow_contraction_2])

```


## 9&nbsp;&nbsp;Selected References
1. A. Malevanets & R. Kapral, *J. Chem. Phys.* **110** (1999) 8605 – original SRD paper.
2. T. Ihle & D. M. Kroll, *Phys. Rev. E* **67** (2003) 066705 – transport coefficients.
3. G. Gompper *et al.*, *Adv. Polym. Sci.* **221** (2009) 1 – comprehensive review.
4. P. Español & P. Warren, *Europhys. Lett.* **30** (1995) 191 – DPD comparison.
5. M. Ripoll, G. Gompper et al., *Phys. Rev. E* **72**, *016701* (2005) 
6. HOOMD‑blue v5.1.0 MPCD documentation (https://hoomd-blue.readthedocs.io/).