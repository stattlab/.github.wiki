# Random Walk Chain Generators

Three ways to generate 3D polymer chains are presented in this page, each returning a NumPy array \((N, 3)\) for \(N\) monomers:

1. **Non‐Reversal Random Walk**  
   - Samples bond angles from a truncated normal distribution (centered on ~52°).  
   - **Disallows** angles more than 90° away from the previous bond (\(\mathbf{b}_{\mathrm{old}} \cdot \mathbf{b}_{\mathrm{new}} \ge 0\)).  
   - Helps avoid immediate “backtracking.”

2. **Self‐Avoiding Random Walk**  
   - Samples bond angles from a truncated normal distribution.  
   - **Rejects** any new monomer that would lie within some `excluded_dist` of previously placed monomers.  
   - Good for preventing initial overlaps.

3. **Stiff Random Walk**  
   - Same random‐angle approach, but uses a **narrow** distribution (e.g., ±5°) around a chosen mean angle (often 52°).  
   - No additional constraints on reversal or overlap.  
   - Results in a chain that is “stiffer” on average.

---

```python
# random_walks.py

import numpy as np
import random
import math

def truncated_normal(mean, std, lower, upper):
    """Draw from a normal distribution clipped to [lower, upper]."""
    while True:
        val = random.gauss(mean, std)
        if lower <= val <= upper:
            return val

def _place_next_bond_random_angle(prev_bond, bond_length, angle_mean_deg, angle_std_deg):
    """
    Internal helper: create a new bond of length `bond_length` at a random angle
    drawn from [angle_mean_deg ± angle_std_deg], truncated to [0,180], 
    plus a random dihedral around the old bond in 3D.
    """
    prev_len = np.linalg.norm(prev_bond)
    if prev_len < 1e-14:
        # If the old bond is effectively zero length, pick any random direction
        new_dir = np.random.randn(3)
        new_dir /= np.linalg.norm(new_dir)
        return bond_length * new_dir

    # sample the angle in [0°,180°]
    the_deg = truncated_normal(angle_mean_deg, angle_std_deg, 0.0, 180.0)
    theta = math.radians(the_deg)

    # local frame: ez along prev_bond
    ez = prev_bond / prev_len
    trial_axis = np.array([1.0, 0.0, 0.0])
    if abs(np.dot(ez, trial_axis)) > 0.99:
        trial_axis = np.array([0.0, 1.0, 0.0])
    ex = np.cross(ez, trial_axis)
    ex_len = np.linalg.norm(ex)
    if ex_len < 1e-14:
        trial_axis = np.array([0.0, 1.0, 0.0])
        ex = np.cross(ez, trial_axis)
        ex_len = np.linalg.norm(ex)
    ex /= ex_len
    ey = np.cross(ez, ex)

    # random dihedral in [0, 2π)
    phi = 2.0 * math.pi * random.random()
    cos_t = math.cos(theta)
    sin_t = math.sin(theta)

    local_x = sin_t * math.cos(phi)
    local_y = sin_t * math.sin(phi)
    local_z = cos_t

    return bond_length * (local_x*ex + local_y*ey + local_z*ez)


def generate_non_reversal_angle_walk(N, bond_length=0.5,
                                     angle_mean_deg=52.0, angle_std_deg=30.0,
                                     max_tries=10000):
    """
    1) Non-Reversal Random Walk:
       - Samples angles around angle_mean_deg ± angle_std_deg
       - Disallows bond angles > 90° wrt. previous bond (dot(prev, new) >= 0).
    """
    if N <= 1:
        return np.zeros((N,3))

    path = np.zeros((N,3))
    first_dir = np.random.randn(3)
    first_dir /= np.linalg.norm(first_dir)
    path[1] = first_dir * bond_length

    tries_used = 0
    for i in range(2, N):
        prev_bond = path[i-1] - path[i-2]
        while True:
            tries_used += 1
            if tries_used > max_tries:
                raise RuntimeError("Too many attempts for non-reversal chain.")
            new_bond = _place_next_bond_random_angle(prev_bond, bond_length,
                                                     angle_mean_deg, angle_std_deg)
            # ensure dot >= 0 => angle <= 90° wrt. old bond
            if np.dot(prev_bond, new_bond) >= 0:
                path[i] = path[i-1] + new_bond
                break
    return path

def generate_self_avoiding_angle_walk(N, bond_length=0.5,
                                      angle_mean_deg=52.0, angle_std_deg=30.0,
                                      excluded_dist=0.5,
                                      max_tries=20000):
    """
    2) Self-Avoiding Random Walk (continuous):
       - Angles around angle_mean_deg ± angle_std_deg
       - Rejects new monomer if within excluded_dist of existing monomers
    """
    if N <= 1:
        return np.zeros((N,3))

    path = np.zeros((N,3))
    first_dir = np.random.randn(3)
    first_dir /= np.linalg.norm(first_dir)
    path[1] = first_dir * bond_length

    def too_close(candidate, coords, dist):
        for c in coords:
            if np.linalg.norm(candidate - c) < dist:
                return True
        return False

    tries_used = 0
    for i in range(2, N):
        prev_bond = path[i-1] - path[i-2]
        while True:
            tries_used += 1
            if tries_used > max_tries:
                raise RuntimeError("Too many attempts for self-avoiding chain.")
            new_bond = _place_next_bond_random_angle(prev_bond, bond_length,
                                                     angle_mean_deg, angle_std_deg)
            candidate = path[i-1] + new_bond
            if not too_close(candidate, path[:i], excluded_dist):
                path[i] = candidate
                break
    return path

def generate_stiff_random_walk(N, bond_length=0.5,
                               angle_mean_deg=52.0, angle_std_deg=5.0):
    """
    3) "Stiff" Random Walk:
       - Narrow distribution => angles remain near angle_mean_deg
       - No overlap or reversal checks
    """
    if N <= 1:
        return np.zeros((N,3))

    path = np.zeros((N,3))
    first_dir = np.random.randn(3)
    first_dir /= np.linalg.norm(first_dir)
    path[1] = first_dir * bond_length

    for i in range(2, N):
        prev_bond = path[i-1] - path[i-2]
        new_bond = _place_next_bond_random_angle(prev_bond, bond_length,
                                                 angle_mean_deg, angle_std_deg)
        path[i] = path[i-1] + new_bond

    return path
```

---

## How to Call These Functions

```python
# example_usage.py

import random_walks

# Non-reversal: prevents angles > 90°
chain_nonrev = random_walks.generate_non_reversal_angle_walk(
    N=50, 
    bond_length=0.5, 
    angle_mean_deg=52.0, 
    angle_std_deg=30.0
)

# Self-avoiding: reject placements that are too close
chain_saw = random_walks.generate_self_avoiding_angle_walk(
    N=50, 
    bond_length=0.5, 
    angle_mean_deg=52.0, 
    angle_std_deg=30.0,
    excluded_dist=0.4
)

# Stiff: narrow angle distribution => ~52 ± 5°
chain_stiff = random_walks.generate_stiff_random_walk(
    N=50, 
    bond_length=0.5, 
    angle_mean_deg=52.0, 
    angle_std_deg=5.0
)

# Each result is a (N,3) array of monomer coordinates
print("Non-reversal shape:", chain_nonrev.shape)
print("Self-avoiding shape:", chain_saw.shape)
print("Stiff shape:", chain_stiff.shape)

# Place 'chain_nonrev' (for example) into your HOOMD snapshot or other usage
```

Below is a **continuation** of the previously provided Markdown documentation. It focuses on **animating** your generated chains, showing how to produce a dynamic 3D visualization that illustrates each monomer being added step by step. You can integrate this with any of the chain-generation functions (non-reversal, self-avoiding, stiff, etc.) by simply passing the final coordinates into the animation routine.

---

## Animating the Chain Growth

Sometimes you want to **visualize** how a generated chain “grows” from its first monomer to its last. The code snippet below uses **matplotlib**’s 3D capabilities and **FuncAnimation** to create an MP4 animation of the chain.

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation

def animate_chain_3d(path, filename='chain.mp4'):
    """
    Given a (N,3) array 'path', produce a 3D animation and save to 'filename'.
    Each frame shows more of the chain, from the first monomer up to the full length.
    """
    fig = plt.figure()
    ax = fig.add_subplot(projection='3d')

    # We'll update a single line object on every frame
    line, = ax.plot([], [], [], 'o-', lw=2, markersize=4)

    # Determine min/max positions so we can set axis limits with a margin
    min_xyz = np.min(path, axis=0)
    max_xyz = np.max(path, axis=0)
    pad = 1.0

    def init():
        # Configure the initial 3D axes
        ax.set_xlim(min_xyz[0] - pad, max_xyz[0] + pad)
        ax.set_ylim(min_xyz[1] - pad, max_xyz[1] + pad)
        ax.set_zlim(min_xyz[2] - pad, max_xyz[2] + pad)
        ax.set_xlabel("X")
        ax.set_ylabel("Y")
        ax.set_zlabel("Z")
        return (line,)

    def update(frame):
        # Plot up to 'frame' monomers in the chain
        line.set_data(path[:frame, 0], path[:frame, 1])
        line.set_3d_properties(path[:frame, 2])
        return (line,)

    # Create the animation
    ani = FuncAnimation(
        fig, update, frames=len(path),
        init_func=init, blit=False, interval=100
    )

    # Save the animation to MP4 (requires ffmpeg)
    ani.save(filename, writer='ffmpeg', fps=10)
    plt.close(fig)
```

### Steps to Animate Your Chain

1. **Install `ffmpeg`** (so that matplotlib can save MP4 files).
2. **Generate the Chain** using one of the **random_walks** methods:
   ```python
   from random_walks import generate_stiff_random_walk
   chain_stiff = generate_stiff_random_walk(
       N=50,
       bond_length=0.5,
       angle_mean_deg=52.0,
       angle_std_deg=5.0
   )
   ```
3. **Call `animate_chain_3d`** on the result:
   ```python
   animate_chain_3d(chain_stiff, filename="stiff_chain_animation.mp4")
   ```
4. **Open** the resulting `stiff_chain_animation.mp4` to see a step-by-step depiction of how the monomers are placed in 3D.

### Customizing the Animation

- **`interval=100`**: Increase or decrease the time in milliseconds between animation frames.  
- **`fps=10`**: Frames per second in the output file.  
- **Axis labels and plot style**: Modify the `init` function to change the 3D camera or labeling.  
- **Marker or line style**: Adjust the `line, = ax.plot(..., 'o-', ...)` to change marker shapes, colors, or line widths.

---

By combining these **chain generation** methods with this **animation** snippet, you can easily **visualize** how each chain is formed and gain better intuition about the distribution of angles, chain stiffness, and overall polymer conformation.