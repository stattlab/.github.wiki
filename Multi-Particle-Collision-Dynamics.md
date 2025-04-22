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


## 6&nbsp;&nbsp;Selected References
1. A. Malevanets & R. Kapral, *J. Chem. Phys.* **110** (1999) 8605 – original SRD paper.
2. T. Ihle & D. M. Kroll, *Phys. Rev. E* **67** (2003) 066705 – transport coefficients.
3. G. Gompper *et al.*, *Adv. Polym. Sci.* **221** (2009) 1 – comprehensive review.
4. P. Español & P. Warren, *Europhys. Lett.* **30** (1995) 191 – DPD comparison.
5. M. Ripoll, G. Gompper et al., *Phys. Rev. E* **72**, *016701* (2005) 
6. HOOMD‑blue v5.1.0 MPCD documentation (https://hoomd-blue.readthedocs.io/).