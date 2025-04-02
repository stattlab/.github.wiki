
This page explains the step-by-step process to set up HOOMD-blue (version 5.1.0) along with azplugins (version 1.1.0) on CampusCluster. We use a dedicated Conda environment, load the necessary modules (CUDA, etc.), install dependencies from conda-forge, and build the software using Ninja.  

---

## Table of Contents

- Step 1: Create and Activate a Conda Environment
- Step 2: Load the CUDA Module and Anaconda3
- Step 3: Install Additional Dependencies
- Step 4: Build and Install HOOMD-blue 5.1.0
- Step 5: Build and Install azplugins 1.1.0
- Step 6: Verify the Installation
- Troubleshooting Tips

---


## Step 1: Create and Activate a Conda Environment

Start by creating a new Conda environment, use tha anaconda3/2024.10 as the original python.
```bash
conda create -n hoomd_env python -c conda-forge 
conda activate hoomd_env
```

---

## Step 2: Load the CUDA Module

On CampusCluster, load the appropriate CUDA module. For example:

```bash
module load cuda/12.6
module load anaconda3/2024.10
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
cmake -B build -S . -GNinja -DENABLE_GPU=ON -DENABLE_HPMC=OFF -DENABLE_METAL=OFF
cd build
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

2. **Create a Build Directory and Configure with CMake :**

```bash
cmake -B build/azplugins -S azplugins
cmake --build build/azplugins
cmake --install build/azplugins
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



-------------------------
## Delta Cluster installation

This page explains the step-by-step process to set up HOOMD-blue (version 5.1.0) along with azplugins (version 1.1.0) on Delta. We use a dedicated Conda environment, load the necessary modules (CUDA, etc.), install dependencies from conda-forge, and build the software using CMake and Make.

---

## Table of Contents

- Step 1: Load the CUDA Module and Anaconda3  
- Step 2: Create and Activate a Conda Environment  
- Step 3: Install Additional Dependencies  
- Step 4: Build and Install HOOMD-blue 5.1.0  
- Step 5: Build and Install azplugins 1.1.0  
- Step 6: Verify the Installation  
- Troubleshooting Tips  

---

## Step 1: Load the CUDA Module and Anaconda3

On Delta, load the appropriate modules:

```bash
module load cue-login-env/1.1
module load slurm-env/0.1
module load default-s11
module load anaconda3_gpu/23.9.0
module load cuda/11.8.0
```

Make sure `nvcc` is in your PATH:

```bash
which nvcc
```

---

## Step 2: Create and Activate a Conda Environment

Create a new Conda environment:

```bash
conda create -n hoomd_5_azp python=3.10 -c conda-forge -y
conda activate hoomd_5_azp
```

---

## Step 3: Install Additional Dependencies

Install required dependencies from conda-forge:

```bash
conda install -c conda-forge eigen pybind11 cmake make gsd freud ovito -y
```

---

## Step 4: Build and Install HOOMD-blue 5.1.0

1. **Clone the Repository and Initialize Submodules:**

```bash
git clone --branch v5.1.0 https://github.com/glotzerlab/hoomd-blue.git hoomd-blue-5.1.0
cd hoomd-blue-5.1.0
git submodule update --init
```

2. **Create a Build Directory and Configure with CMake:**

```bash
mkdir build
cd build
cmake .. \
  -DCMAKE_INSTALL_PREFIX=$CONDA_PREFIX \
  -DENABLE_GPU=ON \
  -DCMAKE_CUDA_ARCHITECTURES=70
```

3. **Build and Install Using Make:**

```bash
make -j$(nproc)
make install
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

2. **Create a Build Directory and Configure with CMake:**

```bash
mkdir build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=$CONDA_PREFIX
```

3. **Build and Install:**

```bash
make -j$(nproc)
make install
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
cmake .. -DCMAKE_VERBOSE_MAKEFILE:BOOL=ON
```

- **.bashrc Conflicts:**  
Make sure your `.bashrc` doesn't preload modules like `cuda/11.8.0` or `gcc` in conflicting ways.

---

By following these steps, you should have a working installation of HOOMD-blue 5.1.0 with azplugins 1.1.0 on Delta using CMake and Make.

