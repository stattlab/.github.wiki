# Install LAMMPS

Instructions on how to install lammps using cmake are here:  
<https://lammps.sandia.gov/doc/Build_cmake.html>  
and all sorts of package options are here:  
<https://lammps.sandia.gov/doc/Build_package.html>

In general, it follows the very same (git) recipe for any installation:

```
cd programs/
git clone https://github.com/lammps/lammps.git
cd lammps/
mkdir build
cd build/
cmake ../cmake -DCMAKE_INSTALL_PREFIX="~/Programs/lammps-19Sep2019" -DPKG_MOLECULE=yes -DPKG_OPT=yes
make install
```

Lammps stores its cmake files NOT in the main directory but in a subdirectory called *cmake*, so *../cmake* has to be used to tell cmake where to look for them. Use *ccmake .* after you executed cmake to see all the options (*-DPKG\_\...=yes*) there are for configuring lammps packages.

You can do *make install -j4* to use four cores for compiling, it should be faster. The lammps executable will be in the folder `~/Programs/lammps-19Sep2019/bin` and is commonly called `lmp`.

---

# Install LAMMPS with MPI

Lammps will need MPI to run efficiently, so load the appropriate modules on the cluster. For compiling Lammps with MPI add the flag `-DBUILD_MPI=yes` to the *cmake* above. When running the *cmake* command, it should include output like:

```
-- Found MPI_CXX: /usr/local/Cellar/open-mpi/4.0.5/lib/libmpi.dylib (found version "3.1")
-- Found MPI: TRUE (found version "3.1")
```

After compiling, the executable now should be able to be run in parallel:

```bash
mpirun -n 2 ~/Programs/lammps-19Sep2019/bin/lmp -i lammps.init
```

...without modifications to the input scripts. It should tell you:
- *1 by 1 by 2 MPI processor grid* and  
- *97.1% CPU use with 2 MPI tasks x no OpenMP threads*  

or similar when you run it.

### ⚠️ A possible problem with LAMMPS MPI

Even though installation and cmake outputs seem normal, `mpirun -np 4` may run 4 of the same simulation instead of parallelizing the same simulation by 4. If that is the case, the solution may be:

- Remove the current lammps build  
- Reinstall/install open-MPI with:

  ```
  sudo apt-get install openmpi-bin libopenmpi-dev
  ```

- Rebuild lammps as before

---

# Run LAMMPS

To get started, this is a typical lammps input file:

```
# 1. Create simulation box and initialize system
units lj
atom_style atomic
boundary p p p
pair_style lj/cut 1.12246
pair_modify shift yes
region box block 0 13.6798 0 13.6798 0 13.6798 units box
create_box 1 box

# 2. Set model parameters
mass 1 1
pair_coeff 1 1 1.0 1.0 1.12246

# 3. Run settings
timestep 0.005
run_style verlet

# 4. Create atoms
create_atoms 1 random 2048 59175 box

# 5. Output and dump settings
thermo 10000
thermo_style custom step temp epair pe etotal lx ly lz vol pxx pyy pzz press atoms
thermo_modify norm no
fix thermo_print all print 10000 "$(step) $(temp) $(epair) $(pe) $(etotal) $(lx) $(ly) $(lz) $(vol) $(pxx) $(pyy) $(pzz) $(press) $(atoms)" append thermo.out screen no title "# step temp epair pe etotal lx ly lz vol pxx pyy pzz press atoms"
dump 1 all custom 100000 tg.lmpdump id type x y z
dump_modify 1 sort id append yes
restart 50000 restart.1 restart.2

# 6. Apply initial velocities, minimize initial config, define integrator
neigh_modify every 1 delay 0 check yes
velocity all create 1.0 73241 dist gaussian units box
minimize 1.0e-4 1.0e-6 1000000 100000000

# 7. Equilibrate
fix nvt all nvt temp 1.0 1.0 1.0
fix mom all momentum 1 linear 1 1 1 rescale
write_data data.init
run 1000000
write_data data.inter
write_restart restart.inter
```

This input will run a WCA (i.e., LJ with cutoff 1.12246 shifted to zero at cutoff) fluid with 2048 particles in a 13.6798³ box.

---

**Useful link:**  
[[ICME Polymer Simulation Tutorial (MS State)](https://icme.hpc.msstate.edu/mediawiki/index.php/LAMMPS_Polymer.html)](https://icme.hpc.msstate.edu/mediawiki/index.php/LAMMPS_Polymer.html)

---

Let me know if you want a version with images, links in buttons, or more CampusCluster-specific notes!


---
# LAMMPS on CampusCluster (with SLLOD Support)

LAMMPS Installation on Illinois CampusCluster (with SLLOD Support)
This guide summarizes the steps to install LAMMPS with SLLOD support on the Illinois CampusCluster. The instructions have been tested using:

- **GCC 13.3.0**
- **OpenMPI 5.0.1** (built with GCC 13.3.0)
- **CMake** (version ≥3.31.6)

---

## Prerequisites

Ensure that your environment has the following set up:

- **Compiler:** GCC 13.3.0
- **MPI:** OpenMPI 5.0.1
- **Build System:** CMake (and optionally gmake)
- (Optional) **Conda Environment:** Activate if needed

---

## Step 1: Load Environment and Modules

Even if you prefer not to load modules inside your script, it’s important that your environment includes the proper paths for the compilers and MPI wrappers. For example:

```bash
module purge
module load gcc/13.3.0
module load openmpi/5.0.1-gcc-13.3.0
module load cmake
```

---

## Step 2: Clone the LAMMPS Repository

Create a directory for your programs, clone the LAMMPS source, and enter the repository:

```bash
mkdir -p ~/Programs
cd ~/Programs
git clone https://github.com/lammps/lammps.git
cd lammps
```

---

## Step 3: Configure the Build with CMake

Create a build directory, clear any existing cache (if necessary), and configure the build. This example enables the required packages including `USER-MISC` for SLLOD, and also sets the MPI compilers explicitly:

```bash
mkdir build
cd build

cmake ../cmake \
  -DCMAKE_INSTALL_PREFIX="$HOME/Programs/lammps-19Sep2019" \
  -DPKG_MOLECULE=yes \
  -DPKG_OPT=yes \
  -DPKG_USER-MISC=yes \
  -DPKG_KSPACE=yes \
  -DBUILD_MPI=yes \
  -DCMAKE_C_COMPILER=mpicc \
  -DCMAKE_CXX_COMPILER=mpicxx
```

---

## Step 4: Build and Install LAMMPS

Build the project using 8 cores (adjust `-j8` as needed) and install:

```bash
make -j8
make install
```

---

## Step 5: Verify the SLLOD Build

Ensure that the SLLOD fix is available by checking the LAMMPS help output:

```bash
~/Programs/lammps-19Sep2019/bin/lmp -h | grep sllod
```

You should see an entry like `nvt/sllod` in the output, confirming that SLLOD support is enabled.

---


# Updated Commands for Build with SLLOD and GPU support : 

## Step 1: Load Environment and Modules


```bash
module load gcc/13.3.0
module load openmpi/5.0.1-gcc-13.3.0
module load cuda/12.6
```


## Step 2: Clone the LAMMPS Repository

Create a directory for your programs, clone the LAMMPS source, and enter the repository:

```bash
mkdir -p ~/Programs
cd ~/Programs
git clone https://github.com/lammps/lammps.git
cd lammps
```

---

## Step 3: Configure the Build with CMake

Create a build directory, clear any existing cache (if necessary), and configure the build. This example enables the required packages including `USER-MISC` for SLLOD, and also sets the MPI compilers explicitly:

```bash
mkdir build
cd build

 cmake ../cmake   -DCMAKE_INSTALL_PREFIX="$HOME/Programs/lammps-13Aug2025"   -DPKG_MOLECULE=yes   -DPKG_OPT=yes   -DPKG_USER-MISC=yes   -DPKG_KSPACE=yes  -DPKG_GPU=ON -DBUILD_MPI=OFF
```

---

## Step 4: Build and Install LAMMPS

Build the project using 8 cores (adjust `-j8` as needed) and install:

```bash
make -j8
make install
```

---

## Step 5: Verify the SLLOD Build

Ensure that the SLLOD fix is available by checking the LAMMPS help output:

```bash
~/Programs/lammps-19Sep2019/bin/lmp -h | grep sllod
```

You should see an entry like `nvt/sllod` in the output, confirming that SLLOD support is enabled.

---