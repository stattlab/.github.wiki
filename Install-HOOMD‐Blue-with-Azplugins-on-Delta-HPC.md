# Installing HOOMD-blue with azplugins on Delta (HPC)

This page provides step-by-step instructions for building **HOOMD-blue v5.3.1** with **azplugins (main branch)** on Delta HPC. It includes module setup, environment creation, building from source, and verification.

---

## 1. Load required modules

```bash
module purge
module load gcc/11.4.0 cuda/12.4.0 cmake/3.27.9 git
```

---

## 2. Create a clean conda environment

```bash
conda create -n hoomd-5-azplugins python=3.10 pip
conda activate hoomd-5-azplugins
```

---

## 3. Clone HOOMD-blue and azplugins

```bash
mkdir -p ~/programs && cd ~/programs

# HOOMD-blue
git clone -b release-5.3.1 https://github.com/glotzerlab/hoomd-blue.git

# azplugins
git clone https://github.com/mphowardlab/azplugins.git
cd azplugins
git checkout main
```

---

## 4. Build HOOMD-blue

```bash
cd ~/programs
cmake -B build/hoomd -S hoomd-blue \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_COMPILER=$CC \
  -DCMAKE_CXX_COMPILER=$CXX \
  -DENABLE_GPU=ON \
  -DENABLE_MPI=OFF

cmake --build build/hoomd -j 8
cmake --install build/hoomd --prefix "$CONDA_PREFIX"
```

---

## 5. Build azplugins

```bash
cd ~/programs
cmake -B build/azplugins -S azplugins \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_COMPILER=$CC \
  -DCMAKE_CXX_COMPILER=$CXX \
  -DHOOMD_DIR="$CONDA_PREFIX/lib/cmake/hoomd"

cmake --build build/azplugins -j 8
cmake --install build/azplugins --prefix "$CONDA_PREFIX"
```

---

## 6. Verify installation

Run inside the environment:

```bash
python - <<'PY'
import importlib.util as iu, hoomd, hoomd.azplugins
from hoomd import version
print("HOOMD:", version.version, iu.find_spec("hoomd").origin)
print("hoomd.azplugins:", iu.find_spec("hoomd.azplugins").origin)
PY
```

Expected output:
```
HOOMD: 5.3.1 /path/to/env/lib/python3.10/site-packages/hoomd/__init__.py
hoomd.azplugins: /path/to/env/lib/python3.10/site-packages/hoomd/azplugins/__init__.py
```

---

✅ You now have **HOOMD-blue 5.3.1 + azplugins** installed and ready on Delta.