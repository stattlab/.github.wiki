## **Measuring Diffusion Coefficient and Relaxation Time**

To characterize polymer chain dynamics in solution or melt simulations, we compute:
- **Diffusion Coefficient (D):** Derived from the **mean squared displacement (MSD)** of the polymer center of mass (COM).
- **Relaxation Time (τ_relax):** Defined as **τ_relax = Rg² / D**, where Rg is the **radius of gyration**.
- **There is also the colloquium definition for the relaxation time, stating that it is the time needed for a chain to diffuse each own size $$R_g^2$$ in the msd curve of the melt.


### **Methodology**

The calculation follows these key steps:

1. **Run multiple simulation replicas** (recommended: 4-5) for better statistical accuracy.
2. **Compute the radius of gyration (Rg) over time - look also here [Radius of Gyration](Radius-of-Gyration)
:**
   - Unwrap polymer coordinates.
   - Compute the polymer center of mass (COM).
   - Calculate Rg² and Rg for each frame.
3. **Compute the mean squared displacement (MSD) of polymer COM- look also here [Mean Squared Displacement](Mean-Squared-Displacement):**
   - Extract polymer COM trajectory.
   - Calculate MSD as ⟨(r(t) - r(0))²⟩ over time.
   - Differentiate MSD to obtain the diffusion coefficient **D(t)**.
4. **Identify steady plateau in D(t):**
   - Plot **D(t) vs. time** with error bands.
   - Select a stable region for fitting **D(t)**.
   - Compute the plateau average and standard error.
5. **Calculate the relaxation time**:
  τ = Rg²/D

```python
import numpy as np
import gsd.hoomd
import freud
import matplotlib.pyplot as plt

# User-defined parameters
gsd_file = "simulation.gsd"
timestep = 0.005  # Simulation timestep
factor = 6  # (2*d) for 3D diffusion
Rg_value = 4.83  # Example: Rg from precomputed data

# Read trajectory and compute MSD
traj = gsd.hoomd.open(gsd_file, 'r')
msd_calc = freud.msd.MSD(mode='window')

com_positions = []  # Store center-of-mass positions per frame
time_list = []

# Extract polymer COM trajectory
for frame in traj:
    pos = frame.particles.position + frame.particles.image * frame.configuration.box[:3]
    com = np.mean(pos, axis=0)
    com_positions.append(com)
    time_list.append(frame.configuration.step * timestep)

com_positions = np.array(com_positions)
time_array = np.array(time_list)

# Compute MSD
msd_calc.compute(com_positions)
msd_values = np.mean(msd_calc.particle_msd, axis=1)  # Average over chains

# Compute D(t) = (1/factor) * dMSD/dt
D_t = np.gradient(msd_values, time_array) / factor

# Identify steady plateau region for D
tmin, tmax = 3e3, 3e4  # Example: Define time window
mask = (time_array >= tmin) & (time_array <= tmax)
D_plateau = np.mean(D_t[mask])
D_se = np.std(D_t[mask], ddof=1) / np.sqrt(len(D_t[mask]))

# Compute relaxation time τ_relax = Rg² / D
tau_relax = Rg_value**2 / D_plateau
tau_relax_se = (Rg_value**2 / D_plateau**2) * D_se

# Plot D(t) with plateau region
plt.figure(figsize=(6, 4))
plt.plot(time_array, D_t, label="D(t)", color="red")
plt.fill_between(time_array, D_t - D_se, D_t + D_se, color="green", alpha=0.2)
plt.axhline(D_plateau, color="black", linestyle="--", label=f"Plateau: {D_plateau:.5g} ± {D_se:.5g}")
plt.xlabel("Time")
plt.ylabel("D(t)")
plt.legend()
plt.savefig("D_t_plot.png", dpi=150)
plt.show()

# Print results
print(f"Diffusion Coefficient (Plateau): {D_plateau:.5g} ± {D_se:.5g}")
print(f"Relaxation Time: {tau_relax:.5g} ± {tau_relax_se:.5g}")
```

---

## **Summary**
This method extracts polymer dynamics from **mean squared displacement (MSD)**:
- **D(t) is obtained from MSD differentiation**.
- **A stable plateau region is selected for accurate D estimation**.
- **The relaxation time is computed as Rg²/D**.
