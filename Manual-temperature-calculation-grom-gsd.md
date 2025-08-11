
# How to read velocities from GSD, compute temperature, and plot a y-profile

*This page demonstrates how to compute temperature directly from a GSD file and plot a y-profile. The example script: (i) opens a GSD trajectory, (ii) reads particle velocities, (iii) optionally removes an affine streaming field (iv) removes the mass-weighted center-of-mass (COM) drift, and (v) computes both a global temperature (with the correct degrees of freedom) and a per-slab temperature profile.*

### Why the 3N−3 correction (HOOMD-blue)

**From the HOOMD-blue documentation :**

[HOOMD docs — ThermodynamicQuantities: translational_degrees_of_freedom](https://hoomd-blue.readthedocs.io/en/v3.2.0/module-md-compute.html)

**property translational\_degrees\_of\_freedom**
Number of translational degrees of freedom in the subset.

When using a single integration method on all particles that is momentum conserving, the center of mass motion is conserved and the number of translational degrees of freedom is:
$$N_\text{trans} \;=\; D\,N_\text{sub} \;-\; D\;\frac{N_\text{sub}}{N_\text{tot}} \;-\; N_\text{constraints}(\text{subset})$$

where $D$ is the dimensionality of the system and $N_\text{constraints}$ is the number of degrees of freedom removed by constraints (`hoomd.md.constrain`) in the subset. The fraction $N_\text{sub}/N_\text{tot}$ distributes the momentum conservation constraint evenly when `ThermodynamicQuantities` is applied to multiple subsets.

**Note.** With rigid bodies (`hoomd.md.constrain.Rigid`), $N_\text{sub}$ counts rigid-body centers plus free particles selected by the filter, and $N_\text{tot}$ is the total number of rigid-body centers plus free particles in the whole system. When `Integrator.rigid` is not set, $N_\text{sub}$ is the total number of particles selected by the filter and $N_\text{tot}$ is the total number of particles in the system, regardless of their body value.

**When using multiple integration methods,** a single method on fewer than all particles, or a method that is **not** momentum conserving, `Integrator` assumes that linear momentum is not conserved and **counts** the center-of-mass motion in the DOF:

$$N_\text{trans} \;=\; D\,N_\text{sub} \;-\; N_\text{constraints}(\text{subset})$$

---

## Code steps

1. **Open** the GSD and loop over frames (optionally with a stride).
2. **Read** `position` and `velocity`. If you want a *thermal* temperature under shear, subtract the affine streaming field $\mathbf{v}_\text{stream}=\dot\gamma\,y\,\hat x$.
3. **Remove mass-weighted COM** velocity from the (possibly stream-subtracted) velocities, calculate global Temperature with proper degrees of freedom used.
4. **y-profile:** Bin particles into slabs; for slab $s$,
5. **Plot** $T(y)$ and a density histogram.

---

```python
#!/usr/bin/env python3

import numpy as np
import matplotlib.pyplot as plt
import argparse
from gsd import hoomd
from pathlib import Path

def compute_time_averaged_profiles(filename, shear_rate, n_bins=20, stride=1,
                                   save_global_csv=True):
    traj = hoomd.open(name=filename, mode='r')
    n_frames = len(traj)
    box = traj[0].configuration.box
    Lx, Ly, Lz = box[0], box[1], box[2]
    dy = Ly / n_bins
    slab_volume = Lx * Lz * dy
    y_centers = np.linspace(-Ly/2 + dy/2, Ly/2 - dy/2, n_bins)

    sum_density   = np.zeros(n_bins)
    sum_temp_raw  = np.zeros(n_bins)
    sum_temp_corr = np.zeros(n_bins)
    count = 0

    # storage for global temperature time series
    steps = []
    T_global_series = []
    T_global_corr_series = []

    eps = 1e-10  # avoid divide-by-zero in empty bins

    for frame in range(0, n_frames, stride):
        snap = traj[frame]
        step = getattr(snap.configuration, "step", frame)

        # positions, velocities, masses
        pos = snap.particles.position
        vel = snap.particles.velocity
        try:
            m = snap.particles.mass
        except AttributeError:
            m = np.ones(len(vel), dtype=np.float64)

        #subtract global mass-weighted COM drift
        mtot = np.sum(m)
        vcom = (m[:, None] * vel).sum(axis=0) / max(mtot, eps)
        vel = vel - vcom

        #kinetic temperature with DoF correction
        # N_dof = 3N - 3
        N = len(vel)
        Ndof = max(3 * N - 3, 1)
        v2_mass = m * np.sum(vel**2, axis=1)
        T_global = np.sum(v2_mass) / Ndof

        #optional: global temperature after analytic shear subtraction
        y = pos[:, 1]
        vx_shifted_glob = vel[:, 0] - shear_rate * y
        v_corr_sq_mass = m * (vx_shifted_glob**2 + vel[:, 1]**2 + vel[:, 2]**2)
        T_global_corr = np.sum(v_corr_sq_mass) / Ndof

        # record globals
        steps.append(step)
        T_global_series.append(T_global)
        T_global_corr_series.append(T_global_corr)

        # reuse locally COM-subtracted velocities for profiles
        vx = vel[:, 0]
        v2 = np.sum(vel**2, axis=1)

        # bin index for each particle
        bin_idx = np.floor((y + Ly/2) / dy).astype(int)
        bin_idx = np.clip(bin_idx, 0, n_bins - 1)

        # instantaneous density (per slab)
        density = np.bincount(bin_idx, minlength=n_bins)

        # raw temperature (includes streaming)
        temp_raw = np.bincount(bin_idx, weights=v2, minlength=n_bins) / (3 * density + eps)

        # corrected temperature: subtract analytic streaming v_stream = gamma * y
        vx_shifted = vx - shear_rate * y
        thermal_ke = vx_shifted**2 + vel[:, 1]**2 + vel[:, 2]**2
        temp_corr = np.bincount(bin_idx, weights=thermal_ke, minlength=n_bins) / (3 * density + eps)

        # accumulate time averages
        sum_density   += density / slab_volume
        sum_temp_raw  += temp_raw
        sum_temp_corr += temp_corr
        count += 1

    # time averages
    avg_density   = sum_density   / max(count, 1)
    avg_temp_raw  = sum_temp_raw  / max(count, 1)
    avg_temp_corr = sum_temp_corr / max(count, 1)

    globals_out = {
        "steps": np.asarray(steps),
        "T_global": np.asarray(T_global_series),
        "T_global_corr": np.asarray(T_global_corr_series),
    }

    return y_centers, avg_density, avg_temp_raw, avg_temp_corr, globals_out

def plot_averaged_profiles(y, density, temp_raw, temp_corr, output_prefix):
    fig, ax = plt.subplots(2, 1, figsize=(6, 8), sharex=True)

    ax[0].plot(y, density)
    ax[0].set_ylabel('Avg. Density (particles/volume)')
    ax[0].grid(True)
    ax[0].autoscale()

    ax[1].plot(y, temp_raw, label='With Streaming')
    ax[1].plot(y, temp_corr, label='Without Streaming (γ·y)', linestyle='--')
    ax[1].set_ylabel('Avg. Temperature')
    ax[1].set_xlabel('y')
    ax[1].legend()
    ax[1].grid(True)

    fig.tight_layout()
    fig.savefig(f"{output_prefix}_avg_density_temp_vs_y.png", dpi=300)
    plt.close(fig)

def save_global_temperature_csv(globals_out, out_path):
    data = np.column_stack([globals_out["steps"],
                            globals_out["T_global"],
                            globals_out["T_global_corr"]])
    header = "step,T_global,T_global_corr"
    np.savetxt(out_path, data, delimiter=",", header=header, comments="", fmt="%.10g")

def main():
    parser = argparse.ArgumentParser(
        description=(
            "Compute y-profiles of density and temperature from a HOOMD GSD.\n"
            "Per frame, subtract mass-weighted COM drift; record global kinetic temperature\n"
            "with N_dof=3N-3, and also a version after analytic v_x = γ·y subtraction."
        )
    )
    parser.add_argument("input", help="Input .gsd file")
    parser.add_argument("--gamma", type=float, default=0.0,
                        help="Shear rate γ for analytic streaming profile (default: 0.5)")
    parser.add_argument("--n_bins", type=int, default=100,
                        help="Number of slabs in y (default: 10)")
    parser.add_argument("--stride", type=int, default=1,
                        help="Frame stride for sampling (default: 1)")
    args = parser.parse_args()

    input_path = Path(args.input)
    if not input_path.exists() or input_path.suffix != ".gsd":
        raise FileNotFoundError(f"{args.input} is not a valid .gsd file.")

    # compute and plot
    y, density, temp_raw, temp_corr, globals_out = compute_time_averaged_profiles(
        str(input_path),
        shear_rate=args.gamma,
        n_bins=args.n_bins,
        stride=args.stride
    )
    plot_averaged_profiles(y, density, temp_raw, temp_corr, input_path.stem)

    # save global kinetic temperatures
    csv_path = input_path.with_name(f"{input_path.stem}_global_temperature.csv")
    save_global_temperature_csv(globals_out, csv_path)
    print(f"Saved global kinetic temperature time series to: {csv_path}")

if __name__ == "__main__":
    main()


```

---

## Example command

```bash
python temp_profile.py path/to/simulation.gsd --n-bins 20 --stride 10 --gamma 0.0
```

* Set `--gamma` to your shear rate to remove the affine streaming field before computing the **thermal** temperature.

---

## Notes

