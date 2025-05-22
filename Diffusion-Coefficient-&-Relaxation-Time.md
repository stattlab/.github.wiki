## **Measuring Diffusion Coefficient and Relaxation Time**

To characterize polymer chain dynamics in solution or melt simulations, we compute:
- **Diffusion Coefficient (D):** Derived from the **mean squared displacement (MSD)** of the polymer center of mass (COM).
- **Relaxation Time (τ_relax):** Defined as **τ_relax = Rg² / D**, where Rg is the **radius of gyration**.
- There is also the colloquium definition for the relaxation time, stating that it is the time needed for a chain to diffuse each own size $$R_g^2$$ in the msd curve of the melt.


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
   - Calculate MSD as ⟨(r(t) - r(0))²⟩ over time, and calculate the center-of-mass mean squared displacement.
4. **Differentiate the msd data from step 3, to obtain D(t):**
   - Identify steady plateau in D(t)
   - Plot **D(t) vs. time** with error bands.
   - Select a stable region for fitting **D(t)** - ideally, we would fit the D(t) from multiple replicas, find the best common fittin region from their standard deviation and fit every Diffusion Coefficient in that range.
   - Compute the plateau average and standard error.


```python
import numpy as np
import matplotlib.pyplot as plt
import os
from scipy.optimize import curve_fit

def diffusion_analysis(msd_file, fit_range=None):
    """
    Reads an MSD file, computes the diffusion coefficient D(t), and fits a horizontal line in the fitting range.
    
    Parameters:
    - msd_file (str): Path to the MSD text file.
    - fit_range (tuple): Time range (t_min, t_max) for fitting a horizontal line.

    Outputs:
    - Saves a plot of D(t) with the fitted value.
    - Saves the diffusion data in 'diffusion.txt'.
    """
    if not os.path.exists(msd_file):
        print(f"Error: MSD file not found - {msd_file}")
        return

    data = np.loadtxt(msd_file, comments='#')
    time = data[:, 0]  # Time column
    msd_com = data[:, 3]  # Center-of-mass MSD column

    # Compute d(MSD)/dt using numerical differentiation
    dmsd_dt = np.gradient(msd_com, time)
    
    # Compute D(t) = (1/6) * d(MSD)/dt in 3D 
    D_t = dmsd_dt / 6.0

    if fit_range:
        t_min, t_max = fit_range
        fit_indices = (time >= t_min) & (time <= t_max)
        fit_time = time[fit_indices]
        fit_D_t = D_t[fit_indices]

        def constant_func(t, D_fit):
            return np.full_like(t, D_fit)

        # Perform curve fitting
        popt, _ = curve_fit(constant_func, fit_time, fit_D_t)
        D_fit_value = popt[0]

        print(f"Fitted diffusion coefficient in range {fit_range}: {D_fit_value:.5f}")
    else:
        D_fit_value = None

    # Plot D(t)
    plt.figure(figsize=(6, 4))
    plt.plot(time, D_t, label="D(t)", color="blue")
    
    # Add the fitted horizontal line
    if D_fit_value is not None:
        plt.axhline(D_fit_value, color="red", linestyle="--", label=f"Fitted D = {D_fit_value:.5f}")

    plt.xlabel("Time")
    plt.ylabel("D(t)")
    plt.title("Diffusion Coefficient vs. Time")
    plt.legend()
    plt.tight_layout()
    
    # Save plot
    plot_filename = "D_t_plot.png"
    plt.savefig(plot_filename, dpi=150)
    plt.close()
    print(f"Saved diffusion plot as {plot_filename}")

    # Save diffusion data
    diffusion_filename = "diffusion.txt"
    np.savetxt(diffusion_filename, np.column_stack((time, D_t)), header="time\tD(t)", comments='', delimiter='\t')
    print(f"Saved diffusion data to {diffusion_filename}")

# Example usage
msd_filename = "msd.txt"  # Replace with actual file path
fit_time_range = (50, 200)  # Example fitting range, adjust as needed
diffusion_analysis(msd_filename, fit_range=fit_time_range)

```
5. **Calculate the relaxation time**:
  τ = Rg²/D
---

## **Summary**
This method extracts polymer dynamics from **mean squared displacement (MSD)**:
- **D(t) is obtained from MSD differentiation**.
- **A stable plateau region is selected for accurate D estimation**.
- **The relaxation time is computed as Rg²/D**.

## 