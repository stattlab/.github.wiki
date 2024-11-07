###### Delta Cluster  

User manual can be found here: [Delta User
Guide](https://wiki.ncsa.illinois.edu/display/DSC/Delta+User+Guide ).

Login: `ssh username@login.delta.ncsa.illinois.edu` Note that the
password is DIFFERENT from your usual Illinois account, and that you
need DUO authentication every time you log in.


In order to run simulation on the Delta Cluster, there must be a time allocation for a project available.
The allocations can be managed through the ACCESS account that has been created for the user, and one can check the available time to the user.



****Basic Access and Usage****

SSH Access:

* Connect to Delta using SSH: ssh your_username@delta.ncsa.illinois.edu
* Two-factor authentication (2FA) is often required for login.

SLURM Job Scheduler:

* Jobs are submitted using SLURM with commands like sbatch, squeue, and scancel.
* You can create batch scripts to specify resource requirements and job details.

Modules:

* Delta uses the module command to manage software environments.
* Load a module with module load <module_name> (e.g., module load python).

Data Transfer:

* Use scp or rsync for command-line data transfers ( check the ssh and data management page for more details).
* For larger datasets, use Globus, which provides a robust, reliable way to transfer files.
Documentation and Support
Delta has extensive documentation available through NCSA, covering setup, job management, software, and more.
Reach out to NCSA support if you need help with specific issues or configurations on Delta.


**Note:** The user created for XSEDE accounts or ACCESS accounts are not the same one can use to connect to the Delta Cluster. You must contact NCSA to have your user created for Delta.