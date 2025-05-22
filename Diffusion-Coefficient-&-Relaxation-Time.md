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

## **How to decide fit_time_range**
The example method above requires the user to pass a fit_time_range variable, which determines the domain of t in the MSD that is then used to calculate the diffusion coefficient. 

This is because at small values of t, MSD measurements may be subject to smaller scale motion, that is not visible at the long time scales. Secondarily, at large values of t, MSD is calculated with fewer and fewer samples, and thus increasingly susceptible to statistical noise and outliers.

$$ D = 1/6 * \lim_{t\to\infty} \frac{d\text{MSD}}{dt} $$

### **Brute force**
Using this function and estimating an appropriate time range is an alright approach if your precision and accuracy is not too much of a concern

### **Variance (Standard Deviation) between Replicates
Another, more rigorous method, would be to use the average and variability between replicates as functions of timestep and set cutoff threshholds.

An example is shown below for the Cation and Anion, conducted by Brandon:
![MSD_var_cis_301 15_D](https://github.com/user-attachments/assets/8a69889c-46ed-47a4-8b80-8e1ca6be6e33)

Here in the top graphs, the shaded gray region indicates a maximum cutoff of 110% global diffusion coefficient across all times and replicates​. This sets the criterion for **the shortest delta t** (lower limit)
As long as the diffusion coefficient is at most 110% the global average, the short time effects can be considered absent.

In the bottom graphs, the dotted gray line is 10% of the average diffusion coefficient at that t value​.
This sets the criterion for **the longest delta t** (upper limit)
As long as the standard deviation at any t is less than 10% of the average diffusion coefficient at that t, the variability between replicates can be considered "low", and thus the values are reliable.

Note: the numerical values given here were chosen fairly arbitrarily. Feel free to change them according to your needs.

