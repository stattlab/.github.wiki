Introduction to SLLOD Equations of Motion

The SLLOD equations of motion are a set of equations used in nonequilibrium molecular dynamics (NEMD) simulations to model the behavior of particles under shear flow. These equations are essential for understanding how materials respond to applied shear stresses, making them crucial in the study of rheology and fluid dynamics.

Nonequilibrium Molecular Dynamics (NEMD)

NEMD simulations extend traditional molecular dynamics to systems driven out of equilibrium by external forces, allowing the study of transport properties and response to applied fields.

Shear Flow

Shear flow is a type of deformation where layers of fluid move parallel to each other at different velocities. In simulations, this is typically represented by a linear velocity profile across the system.
SLLOD equations of motion are very accurate in recreating the shear flow field and the deformation of the box, as they are equivalent to classic Newtonian equations of motion with an external force.

SLLOD Equations of Motion

The SLLOD equations combine the standard Newtonian equations of motion with additional terms to account for the imposed shear. They are defined as follows:

<img width="160" alt="Screenshot 2024-07-25 at 15 43 58" src="https://github.com/user-attachments/assets/7a1bdc96-ca2e-43e1-8327-4412b0f7fb63">



where:


<img width="467" alt="Screenshot 2024-07-25 at 15 42 50" src="https://github.com/user-attachments/assets/c6bdf6d7-a2d0-42b3-91ca-5f950e2617e7">



In simple shear flow, the velocity gradient tensor is often represented as:


<img width="242" alt="Screenshot 2024-07-25 at 15 43 24" src="https://github.com/user-attachments/assets/62d983bf-c93b-406c-a8e2-974915f3891f">



Conclusion

The SLLOD equations of motion are a powerful tool in the study of nonequilibrium systems under shear. By accurately modeling the effects of shear flow, they enable researchers to gain deeper insights into the behavior of materials and fluids in practical applications.
Another way to impose shear flow in simulation is by using the Lee-Edwards boundary conditions.

Feel free to adjust this content as needed to fit your specific audience and the overall style of your GitHub wiki.