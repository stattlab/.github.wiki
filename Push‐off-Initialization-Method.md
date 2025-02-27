# **Push-off Initialization Method**

## **Overview**
The **Push-off Initialization Method** is a gradual initialization approach that prevents artificial entanglements and excessive overlaps in polymer simulations. It works by **ramping up the interaction potential strength** (e.g., dissipative particle dynamics (DPD) repulsion parameter) over a set number of simulation steps. Instead of immediately applying strong repulsive forces, which may lead to high energy states and numerical instability, this method **smoothly transitions the system into equilibrium**.

## **Why Use the Push-off Method?**
1. **Prevents Overlaps:** By starting with a weak repulsive interaction and gradually increasing it, the system avoids severe overlaps that could lead to numerical instabilities.
2. **Reduces Artificial Entanglements:** Sudden strong interactions can lock polymer chains into unrealistic conformations. The push-off method allows for gradual relaxation and natural chain conformations.
3. **Ensures Better Equilibration:** The system reaches an equilibrium state with minimal perturbations, leading to more reliable statistical properties.

## **How It Works**
The push-off method is implemented as a **custom updater** in HOOMD-blue:
- A **custom action** updates the DPD interaction parameter `A` from an initial small value (`A=0`) to its final value (`A=100`).
- The **update occurs every step**, adjusting `A` based on the fraction of push-off steps completed.
- This ensures a **smooth increase in repulsion strength** while the simulation runs.

## **Applying the Push-off Method in HOOMD**
To apply the push-off initialization in HOOMD-blue, a **custom updater** is defined and attached to the simulation. Below is a relevant code snippet:

```python
class DPDParameterModifier(hoomd.custom.Action):
    def __init__(self, dpd, push_off_steps, initial_A, final_A):
        super().__init__()
        self.dpd = dpd
        self.push_off_steps = push_off_steps
        self.initial_A = initial_A
        self.final_A = final_A

    def act(self, timestep):
        # Calculate fraction of push-off completed.
        frac = min(timestep / self.push_off_steps, 1.0)
        new_A = self.initial_A + frac * (self.final_A - self.initial_A)
        # Update DPD potential parameters.
        self.dpd.params[('A','A')] = dict(A=new_A, gamma=1.0)

# Setup DPD potential with initial A = 0
nlist = md.nlist.Tree(buffer=0.4)
dpd = md.pair.DPD(nlist=nlist, kT=1.0, default_r_cut=1.0)
dpd.params[('A','A')] = dict(A=0.0, gamma=1.0)  # Initial weak interaction

# Define the custom updater
push_off_steps = 100_000
dpd_modifier = DPDParameterModifier(dpd, push_off_steps, initial_A=0.0, final_A=100.0)
dpd_updater = hoomd.update.CustomUpdater(trigger=hoomd.trigger.Periodic(1), action=dpd_modifier)

# Attach to simulation
sim.operations.updaters.append(dpd_updater)

# Run the push-off stage
sim.run(push_off_steps)
```

One can tune using the updater the method speed. Fast push-off methods which is a common approach for initialization can be applied by reducing the **push_off_steps** parameter.
By using a large number of steps you automatically switch to the Slow push-off method.