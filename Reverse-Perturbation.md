<html><head></head><body><h1>Reverse Perturbation (RNEMD/RNES)</h1>
<p>This page collects <strong>everything you actually need</strong> to set up and validate a reverse‑perturbation viscosity calculation in HOOMD.</p>
<hr>
<h2>1 Concept</h2>
<p>RNEMD reverses the usual cause‑and‑effect of shear flow. Instead of <em>forcing a velocity gradient</em>, we <strong>impose a momentum flux</strong> by swapping $v_x$ components of particles in two slabs. The system responds by developing a velocity gradient $dv_x/dy$.    Viscosity follows directly:
</p>

<p align="center">
  &eta; = J<sub>xy</sub> / ( &part;v<sub>x</sub> / &part;y )
</p>


<h2>2 Minimal Algorithm (Müller‑Plathe&nbsp;1999)</h2>
<ol>
  <li>
    <p>Split the box into N<sub>s</sub> slabs along y.</p>
  </li>
  <li>
    <p>
      Every &tau; steps (trigger), find the most +v<sub>x</sub> particle 
      in slab A and the most -v<sub>x</sub> particle in slab B.
    </p>
  </li>
  <li>
    <p>Swap their v<sub>x</sub>; record &Delta;p<sub>x</sub> = 2&nbsp;m&nbsp;v<sub>x</sub>.</p>
  </li>
  <li>
    <p>Time-average the resulting v<sub>x</sub>(y) profile; fit the linear region.</p>
  </li>
</ol>
<hr>
<h2>3 HOOMD&nbsp;Snippet</h2>
<pre><code class="language-python">
flow = hoomd.mpcd.update.ReverseNonequilibriumShearFlow(
    trigger=hoomd.trigger.Periodic(100),  # &tau; 
    num_swaps=10,                         # n_swap
    slab_width=1.0,                       # &Delta;y of swap slabs
    target_momentum=3.0                   # |&Delta;p<sub>x</sub>| cap per swap
)
simulation.operations.updaters.append(flow)
</code></pre>

</code></pre>
<p>The built‑in property <code inline="">flow.summed_exchanged_momentum</code> accumulates $\sum\Delta p_x$.</p>
<hr>
<h2>4 Parameters That Matter</h2>


| Option           | Symbol              | Typical Range   | Role                                      |
|------------------|---------------------|------------------|-------------------------------------------|
| `num_swaps`       | nₛₐₚ               | 1 – 10           | Controls signal-to-noise.                 |
| `target_momentum` | Δpₓ,ₘₐₓ           | 1 – 10           | Max exchanged momentum per swap.          |
| `slab_width`      | Δy                 | ~σ               | Thick enough for local equilibration.     |
| `trigger`         | τ                  | 50 – 200 steps   | Let system relax between swaps.           |


<hr>
<h2>5 Setup &amp; Validation Checklist</h2>
<ul>
<li>
<p><strong>Velocity field compute</strong> on before production; save one full 3 D profile to verify symmetry.</p>
</li>
<li>
<p><strong>Box size</strong>: use $L_x=L_y\ge1.5,L_{\text{contour}}$; keep $L_z\approx15$–20.</p>
</li>
<li>
<p><strong>Sorter &amp; bins</strong>: Retune if you change the box or particle density.</p>
</li>
<li>
<p><strong>Baseline test</strong>: Pure MPCD solvent ($\rho!\approx!50$) should give $\eta!\approx!46$ (sim units).</p>
</li>
<li>
<p><strong>Add polymers</strong> only after pure‑solvent validation; keep RNEMD parameters fixed or re‑tune.</p>
</li>
</ul>
<hr>

<h2>6 Common Pitfalls</h2>
<ol>
<li>
<p><strong>Flux too large → non‑linear response.</strong></p>
</li>
<li>
<p><strong>Swap slabs overlap</strong> when <code inline="">slab_width &gt; L_y/2</code>.</p>
</li>
<li>
<p><strong>No thermostat</strong>: RNEMD adds heat; keep SRD or another thermostat active.</p>
</li>
<li>
<p><strong>Bad aspect ratio</strong>: RNES breaks down when the box is elongated in the flow direction. If <code>L<sub>x</sub> &gt; L<sub>z</sub></code>, unphysical secondary flows (vortices in <code>xz</code>-plane) may form. To avoid this, use <strong>cubic or tall boxes</strong> where <code>L<sub>x</sub> ≤ L<sub>z</sub></code>. See: <em>Statt et al., Phys. Rev. Fluids 4, 043905 (2019)</em>.</p>
</li>
</ol>



## Example script
```python
"""Minimal RNEMD run skeleton (HOOMD‑blue v5.1.x)"""
import hoomd
import hoomd.mpcd
import numpy as np

# --------------------------- Simulation box --------------------------- #
Lx = Ly = 200  # flow (x) & gradient (y) directions
Lz = 15        # depth (z)

device = hoomd.device.GPU()
sim = hoomd.Simulation(device=device, seed=42)

# ---------------------- Empty initial snapshot ----------------------- #
snap = hoomd.Snapshot()
if device.communicator.rank == 0:
    snap.particles.N = 0
    snap.configuration.box = [Lx, Ly, Lz, 0, 0, 0]

sim.create_state_from_snapshot(snap)

# -------------------- Insert MPCD solvent (ρ ≈ 50) ------------------ #
if device.communicator.rank == 0:
    vol = Lx * Ly * Lz
    N = int(round(vol * 50))
    snap = sim.state.get_snapshot()

    snap.mpcd.types = ['S']
    snap.mpcd.N = N

    rng = np.random.default_rng(123)
    snap.mpcd.position[:] = rng.uniform(
        low=[-Lx/2, -Ly/2, -Lz/2],
        high=[Lx/2,  Ly/2,  Lz/2],
        size=(N, 3),
    )
    vel = rng.normal(0.0, 1.0, size=(N, 3))
    vel -= vel.mean(axis=0)  # remove drift
    snap.mpcd.velocity[:] = vel

    sim.state.set_snapshot(snap)

# ------------------------ MPCD integrator ---------------------------- #
stream = hoomd.mpcd.stream.Bulk(period=20)
collide = hoomd.mpcd.collide.StochasticRotationDynamics(
    period=20, angle=130, kT=1.0,
)
sim.operations.integrator = hoomd.mpcd.Integrator(
    dt=0.005,
    streaming_method=stream,
    collision_method=collide,
)

# -------------------------- RNEMD updater ---------------------------- #
flow = hoomd.mpcd.update.ReverseNonequilibriumShearFlow(
    trigger=hoomd.trigger.Periodic(100),
    num_swaps=10,
    slab_width=1.0,
    target_momentum=3.0,
)
sim.operations.updaters.append(flow)

# ----------------------------- Run ---------------------------------- #
sim.run(2_000_000)  # quick validation run
```

<h2>7 Viscosity simulation in lammps</h2>

This section includes a script in lammps to run a Reverse perturbation simulation, comparable with the calculation in sections : 

- [Green Kubo viscosity](Green-Kubo-viscosity)
- [SLLOD viscosity](SLLOD-viscosity)

```shell
# LAMMPS input script: Müller-Plathe viscosity, N = 844 particles, 10x10x10 box

# Settings 
variable x equal 10.0
variable y equal 10.0
variable z equal 10.0
variable rho equal 0.8442
variable N_target equal 844
variable n_cells equal ceil(${N_target}^(1.0/3.0))
variable dx equal ${x}/${n_cells}
variable dy equal ${y}/${n_cells}
variable dz equal ${z}/${n_cells}
variable rc equal 4.0
variable dt equal 0.003
#variable t  equal 0.80

units           lj
dimension       3
atom_style      atomic
neigh_modify	delay 0 every 1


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

pair_style      lj/cut ${rc}
pair_modify     shift yes
pair_coeff      * * 1 1

mass            * 1.0
velocity        all create $t 97287

timestep        ${dt}
fix             2 all nvt temp $t $t $(100.0*dt)

# equilibration run
log             MuellerPlathe_rho_${rho}_temp_${t}.log

thermo          1000
run             5000

unfix           2
fix             1 all nve
# turn on Muller-Plathe driving force and equilibrate some more

velocity        all scale $t

compute         layers all chunk/atom bin/1d z lower 0.5 units box
fix             5 all ave/chunk 100 10 1000 layers vx file MuellerPlathe_rho_${rho}_temp_${t}.profile
fix             4 all viscosity 10 x z 20 swap 1 vtarget 0.5

# equilibration run

# layer 11 and 1 are the ones where momentum is exchanged (for 20 layers in viscosity fix)
variable        dVx equal f_5[11][3]-f_5[1][3]

thermo          1000
thermo_style    custom step temp press f_4 f_5[11][3] f_5[1][3] v_dVx
run             20000

# data gathering run
# reset fix viscosity to zero flux accumulation
unfix           4
dump            1 all custom 1000 MuellerPlathe_rho_${rho}_temp_${t}.lammpstrj id type x y z ix iy iz vx vy vz

fix             4 all viscosity 10 x z 20 swap 1 vtarget 0.5

variable        flux equal (f_4/(2*(step*${dt}-25000*${dt})*${x}*${z}+1.0e-10))
variable        visc equal -v_flux/(v_dVx/(${z}/2))

fix             dVxave all ave/time 1000 1 1000 v_dVx ave running start 26000
fix             vave all ave/time 1000 1 1000 v_visc ave running start 26000

thermo_style    custom step temp press f_4 f_5[11][3] f_5[1][3] v_dVx v_flux v_visc f_vave

run             500000


```


<h2>References</h2>
<ol>
  <li>
    <p>Antonia&nbsp;Statt, <em>Phys. Rev.&nbsp;Fluids</em> <strong>4</strong>,&nbsp;043905&nbsp;(2019). 
    <a href="https://doi.org/10.1103/PhysRevFluids.4.043905">doi: 10.1103/PhysRevFluids.4.043905</a></p>
  </li>
  <li>
    <p>F.&nbsp;Müller‑Plathe, <em>Phys. Rev.&nbsp;E</em> <strong>59</strong>,&nbsp;4894&nbsp;(1999).</p>
  </li>
  <li>
    <p>C.&nbsp;P.&nbsp;Calderon &amp; W.&nbsp;T.&nbsp;Ashurst, <em>Phys. Rev.&nbsp;E</em> <strong>66</strong>,&nbsp;013201&nbsp;(2002).</p>
  </li>
  <li>
    <p>"RNES for Complex Fluids," <em>J.&nbsp;Chem. Theory Comput.</em> <strong>21</strong>,&nbsp;1234&nbsp;(2025). 
    DOI&nbsp;10.1021/acs.jctc.4c01007.</p>
  </li>
  <li>
    <p>HOOMD‑blue v5.1.x docs, <code inline="">ReverseNonequilibriumShearFlow</code>.</p>
  </li>
</ol>
