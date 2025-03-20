# Installing HOOMD-blue 5.1.0 with azplugins 1.1.0 on CampusCluster

This page explains the step-by-step process to set up HOOMD-blue (version 5.1.0) along with azplugins (version 1.1.0) on CampusCluster. We use a dedicated Conda environment, load the necessary modules (CUDA, etc.), install dependencies from conda-forge, and build the software using Ninja.  

> **Note:**  
> HOOMD-blue and azplugins were built against a NumPy version below 2 (e.g., 1.24) to ensure compatibility.  
> Make sure to adjust paths or module names if your system configuration changes.

---

## Table of Contents

- Step 1: Create and Activate a Conda Environment
- Step 2: Load the CUDA Module
- Step 3: Install Additional Dependencies
- Step 4: Build and Install HOOMD-blue 5.1.0
- Step 5: Build and Install azplugins 1.1.0
- Step 6: Verify the Installation
- Troubleshooting Tips

---


## Step 1: Create and Activate a Conda Environment

Create a new Conda environment with Python 3.9 and pin NumPy to a version below 2 (e.g., 1.24) to ensure compatibility with the HOOMD and azplugins binaries.

```bash
conda create -n hoomd_env python=3.9 "numpy<2" -c conda-forge -y
conda activate hoomd_env
```

---

## Step 2: Load the CUDA Module

On CampusCluster, load the appropriate CUDA module. For example:

```bash
module load cuda/12.6
```

Make sure `nvcc` is in your PATH:

```bash
which nvcc
```

---

## Step 3: Install Additional Dependencies

Install required dependencies from conda-forge:

```bash
conda install -c conda-forge eigen pybind11 ovito gsd freud ninja -y
```

---

## Step 4: Build and Install HOOMD-blue 5.1.0

1. **Clone the Repository and Initialize Submodules:**

   ```bash
   git clone --branch v5.1.0 https://github.com/glotzerlab/hoomd-blue.git hoomd-blue-5.1.0
   cd hoomd-blue-5.1.0
   git submodule update --init
   ```

2. **Create a Build Directory and Configure with CMake (Using Ninja):**

   ```bash
   mkdir build && cd build
   cmake -G Ninja \
     -DCMAKE_INSTALL_PREFIX=$CONDA_PREFIX \
     -DPYTHON_EXECUTABLE="$(which python)" \
     -DENABLE_GPU=ON \
     -DCMAKE_CUDA_COMPILER="$(which nvcc)" \
     -DENABLE_HPMC=OFF \
     -DENABLE_METAL=OFF \
     ..
   ```

3. **Build and Install Using Ninja:**

   ```
   ninja
   ninja install
   ```

---

## Step 5: Build and Install azplugins 1.1.0

1. **Clone and Checkout the Correct Version:**

   ```bash
   cd ../..
   git clone https://github.com/mphowardlab/azplugins.git
   cd azplugins
   git checkout v1.1.0
   ```

2. **Create a Build Directory and Configure with CMake (Using Ninja):**

   ```bash
   mkdir build && cd build
   cmake -G Ninja \
         -DHOOMD_BASE_DIR="$CONDA_PREFIX" \
         -DPYTHON_EXECUTABLE="$(which python)" \
         -DCMAKE_INSTALL_PREFIX="$CONDA_PREFIX" \
         -DENABLE_GPU=ON \
         -DCMAKE_CUDA_COMPILER="$(which nvcc)" \
         ..
   ```

3. **Build and Install Using Ninja:**

   ```
   ninja
   ninja install
   ```

---

## Step 6: Verify the Installation

Test that HOOMD-blue and azplugins have been installed correctly by running the following commands:

```bash
python -c "import hoomd; print('HOOMD version:', hoomd.version.version)"
python -c "import hoomd.azplugins; print('hoomd.azplugins imported successfully')"
```

You should see the HOOMD version (e.g., "5.1.0") and a confirmation that `hoomd.azplugins` was imported.

---

## Troubleshooting Tips

- **SSH Disconnections:**  
  Use `nohup` to prevent build interruptions.
  

  
- **Environment Verification:**  
  Always verify your environment variables:
  ```bash
  echo $CONDA_PREFIX
  which python
  which nvcc
  ```
  
- **CMake Verbosity:**  
  Increase verbosity if configuration hangs:
  ```bash
  cmake -G Ninja ... -DCMAKE_VERBOSE_MAKEFILE:BOOL=ON ..
  ```

---

By following these steps, you should have a working installation of HOOMD-blue 5.1.0 with azplugins 1.1.0 on CampusCluster using Ninja.