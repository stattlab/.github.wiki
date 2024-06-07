###### Iterative Boltzmann Inversion {#iterative_boltzmann_inversion}

Iterative Boltzmann inversion (IBI) is a procedure used to derive
coarse-grained (CG) potentials from underlying atomistic simulation. For
non-bonded potentials we can target the radial distribution function,
and this is physically well-motivated since for dilute systems in the
first approximation, \$g(r)\$ is given simply by the Boltzmann
distribution law, \$g(r) = \\exp(-\\frac{u(r)}{kT})\$ and \$u(r) = -kT
\\log g(r)\$.

This motivates updating the potentials as follows:

\$\$u\_{i+1}(r) = u\_{i}(r) - \\alpha kT
\\log(\\frac{g\_{i}(r)}{g\_{t}(r)})\$\$

Where \$\\alpha\$ is a scaling factor suitably adjusted to prevent large
fluctuations in the updated potential, and \$g\_{t}(r)\$ is the target
rdf.

Boltzmann inversion can also apply to bond and angle potentials, where,
for instance, the bond potential may be harmonic with resting bond
length \$r_0\$:

\$\$V(r) = \\frac{1}{2}K(r-r_0)\^2\$\$

so that the resulting distribution is Gaussian:

\$\$p(r) \\sim \\exp(-\\frac{V(r)}{kT}) =
\\exp\[-\\frac{K}{2kT}(r-r_0)\^2\]\$\$
