# Green Kubo viscosity

## 1. Why use Green–Kubo in equilibrium simulations  
In an equilibrium molecular-dynamics run, transport coefficients (like viscosity) can be obtained from spontaneous thermal fluctuations rather than by driving a non-equilibrium flow. The Green–Kubo relation for shear viscosity η is given by  
$$\eta = \frac{V}{k_{B}T}
       \int_{0}^{\infty}
       \langle P_{xy}(0)\,P_{xy}(t)\rangle dt$$

where:  
- **V** is the system volume  
- **T** the temperature (with $$\(k_{B}T\)$$ in reduced units)  
- **Pₓᵧ** the off-diagonal pressure (stress) tensor component  

**Key steps**  
1. **Record** the shear-stress components at regular time intervals during a long equilibrium trajectory.  
2. **Compute** the autocorrelation function (ACF) of each shear component,  
   $$\[C_{xy}(t_k) = \langle P_{xy}(0)\,P_{xy}(t_k)\rangle,\]$$
   sampled up to a maximum lag $$\(t_{\max}\)$$.  
3. **Numerically integrate** the ACF over time (e.g. via trapezoidal rule) to approximate the infinite-time integral.  
4. **Scale** by $$\(V/k_{B}T\)$$ and average over the three independent shear components (xy, xz, yz) to give the final η.

---

## 2. What HOOMD must log for Green–Kubo viscosity  
To apply the above procedure in HOOMD-blue, your simulation must write out at regular intervals:  
- **Simulation timestep** (integer step index)  
- **All six unique pressure-tensor components**:  
  - Normal components: `Pxx`, `Pyy`, `Pzz`  
  - Shear components:  `Pxy`, `Pxz`, `Pyz`  
- **Box dimensions** (or volume) and coupling parameters:  
  - Box lengths `Lx`, `Ly`, `Lz` (for volume $$\(V=L_xL_yL_z\)$$)  
  - Temperature `T` (to compute $$\(k_{B}T\)$$)  

Typically one uses a HOOMD logger block such as:  
```python
tensor_log = open('pressure_tensor.txt','w')
class LogPressureTensor(hoomd.custom.Action):
    def __init__(self, thermo, fh):
        self.thermo = thermo
        self.fh     = fh
    def act(self, timestep):
        t = self.thermo.pressure_tensor
        self.fh.write(f"{timestep} " + " ".join(f"{v:.6f}" for v in t) + "\n")
        self.fh.flush()

sim.operations.updaters.append(hoomd.update.CustomUpdater(action  = LogPressureTensor(thermo_props, tensor_log),trigger = hoomd.trigger.Periodic(5)))
```
---

## Script for Green Kubo viscosity from HOOMD equilibrium simulation : 

```python
#!/usr/bin/env python3
import numpy as np
import matplotlib.pyplot as plt
import argparse

# arguments
parser = argparse.ArgumentParser(description="Compute GK viscosity from HOOMD pressure tensor data.")
parser.add_argument("--min-steps", type=int, default=None,
                    help="Analyze data starting from this simulation step (exclude earlier steps).")
parser.add_argument("--max-steps", type=int, default=None,
                    help="Analyze data up to this simulation step (exclude later steps).")
args = parser.parse_args()


data_file = "pressure_tensor.txt"   # file storing pressure tensor data
p  = 400         # number of correlation points
s  = 5          # sample interval (in MD timesteps)
dt = 0.01        # MD integration timestep (LJ time units)

kT = 2.0         # single parameter: k_B * T = 2.0 (LJ units)
Lx = 13.03       # box length
Ly = 13.03       # box length
Lz = 13.03       # box length

# load data
data   = np.loadtxt(data_file)
steps  = data[:, 0].astype(int)
Pxx    = data[:, 1]
Pxy    = data[:, 2]
Pxz    = data[:, 3]
Pyy    = data[:, 4]
Pyz    = data[:, 5]
Pzz    = data[:, 6]

# optional : confine measurement to a certain range of steps
valid = np.ones(len(steps), dtype=bool)
if args.min_steps is not None:
    valid &= (steps >= args.min_steps)
if args.max_steps is not None:
    valid &= (steps <= args.max_steps)

steps = steps[valid]
Pxx   = Pxx[valid]
Pxy   = Pxy[valid]
Pxz   = Pxz[valid]
Pyy   = Pyy[valid]
Pyz   = Pyz[valid]
Pzz   = Pzz[valid]

min_step = steps[0]
max_step = steps[-1]
wanted_steps = np.arange(min_step, max_step+1, s)

step_to_index = {st: i for i, st in enumerate(steps)}

sampled_pxy = []
sampled_pxz = []
sampled_pyz = []

for st in wanted_steps:
    if st in step_to_index:
        i = step_to_index[st]
        sampled_pxy.append(Pxy[i])
        sampled_pxz.append(Pxz[i])
        sampled_pyz.append(Pyz[i])

sampled_pxy = np.array(sampled_pxy)
sampled_pxz = np.array(sampled_pxz)
sampled_pyz = np.array(sampled_pyz)
N = len(sampled_pxy)

sampled_pxy -= sampled_pxy.mean()
sampled_pxz -= sampled_pxz.mean()
sampled_pyz -= sampled_pyz.mean()

# compute time correlations
def time_correlation(signal, pmax):
    n = len(signal)
    C = np.zeros(pmax, dtype=float)
    for k in range(pmax):
        if k >= n:
            break
        vals = signal[0 : (n-k)] * signal[k : n]
        C[k] = np.mean(vals)
    return C

Cxy = time_correlation(sampled_pxy, p)
Cxz = time_correlation(sampled_pxz, p)
Cyz = time_correlation(sampled_pyz, p)

# numerical integration (trapezoid), scale by V/kT
def trapezoid_integration(corr):
    delta_t = s * dt
    return np.trapz(corr, dx=delta_t)

# plot the stress autocorrelation functions to verify decay
time_corr = np.arange(len(Cxy)) * s * dt

plt.figure(figsize=(6,4))
plt.plot(time_corr, Cxy, label='Cxy(τ)')
plt.plot(time_corr, Cxz, label='Cxz(τ)')
plt.plot(time_corr, Cyz, label='Cyz(τ)')
plt.xlabel('Time lag τ (LJ units)')
plt.ylabel('Autocorrelation ⟨P(0)P(τ)⟩')
plt.title('Shear‐stress autocorrelation')
plt.legend()
plt.tight_layout()
plt.savefig('stress_acf.png', dpi=300)
# plt.show()   # if you prefer an interactive window



V = Lx * Ly * Lz

int_xy = trapezoid_integration(Cxy)
int_xz = trapezoid_integration(Cxz)
int_yz = trapezoid_integration(Cyz)

scale = V / kT

eta_xy = scale * int_xy
eta_xz = scale * int_xz
eta_yz = scale * int_yz
eta    = (eta_xy + eta_xz + eta_yz) / 3.0

# print results
time_window = p * s * dt
print(f"  p={p}, s={s}, dt={dt} => correlation time window = {time_window:.2f}")
print(f"  # valid samples = {N}")
print(f"  Shear integrals (xy, xz, yz): {eta_xy:.6f}, {eta_xz:.6f}, {eta_yz:.6f}")
print(f"  Average viscosity eta = {eta:.6f} (LJ units)")

# plot cummulative histogram    
def partial_trapz(y, dx):
    n = len(y)
    Y = np.zeros(n, dtype=float)
    area = 0.0
    for i in range(1, n):
        area_segment = 0.5 * (y[i] + y[i-1]) * dx
        area += area_segment
        Y[i] = area
    return Y

delta_t = s * dt
part_xy = partial_trapz(Cxy, delta_t)
part_xz = partial_trapz(Cxz, delta_t)
part_yz = partial_trapz(Cyz, delta_t)

visc_xy = scale * part_xy
visc_xz = scale * part_xz
visc_yz = scale * part_yz
visc_avg = (visc_xy + visc_xz + visc_yz) / 3.0

time_array = np.arange(p) * delta_t

plt.figure(figsize=(6, 4))
plt.plot(time_array, visc_xy, label='η_xy(t)')
plt.plot(time_array, visc_xz, label='η_xz(t)')
plt.plot(time_array, visc_yz, label='η_yz(t)')
plt.plot(time_array, visc_avg, 'k--', label='Average')

plt.xlabel('Time lag (LJ units)')
plt.ylabel('Cumulative viscosity (LJ units)')
plt.title('Green–Kubo Running Integral')
plt.legend()
plt.tight_layout()
plt.savefig('viscosity_gk_trap_calc_3.png', dpi=300)
```
---

### Other common methods for viscosity estimation

1. **SLLOD Non-equilibrium Molecular Dynamics (NEMD)**  
   In SLLOD NEMD, a constant shear rate $$\(\dot\gamma\)$$ is imposed and the system evolves under the SLLOD equations of motion together with Lees–Edwards boundary conditions:
   - **Measuring shear stress**  
     At steady state, the ensemble-average off-diagonal stress $$\(\langle P_{xy}\rangle\)$$ is recorded.
   - **Viscosity calculation**  
$$\eta(\dot\gamma) = -\frac{\langle P_{xy}\rangle}{\dot\gamma}$$  


2) Reverse perturbation simulations
Take a look at page: https://github.com/stattlab/.github/wiki/Reverse-Perturbation

 ---


## Useful references

- [Phys. Rev. B **37**, 5677 (1988)](https://doi.org/10.1103/PhysRevB.37.5677)  
- [J. Chem. Phys. **116**, 6058 (2002)](https://doi.org/10.1063/1.1421362)  