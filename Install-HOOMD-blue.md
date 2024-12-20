# Installing from Binaries 

If you only want to run it and not modify it in any way:
```bash
conda install -c conda-forge hoomd # latest cpu/gpu version - should autodetect 
conda install -c conda-forge/label/cf201901 hoomd # install 2.9
```

The official instructions are here:
<https://hoomd-blue.readthedocs.io/en/stable/installation.html#compiling-from-source>
and you should always check them first, read everything before you start
executing commands. Then, go through the instructions from top to
bottom. Because it works on all systems including clusters, and works
with plugins, compiling from source is preferred by far. However, Antonia has pre-built hoomd modules on the campus cluster, which may be appropriate for your cases. See the campus cluster page to find how to use this.

All installations follow the same basic steps:

- install prerequisites (depends on operating system) 
- download source code (using [git](https://git-scm.com/ )` from [https://github.com/glotzerlab/hoomd-blue](https://github.com/glotzerlab/hoomd-blue)`) 
- compile source code ([cmake](https://cmake.org/cmake/help/latest/guide/tutorial/index.html )` 
- install source code (using cmake, into a directory in the users home, commonly `*`~/programs`*` or similar)`



# Updated installation hoomd-4.8.0 with azplugins-v1 from source

* make sure you have cmake 3.15 or higher, pybind11 (2.12.0), eigen, git, python 3, numpy
* Delete all prior attempts, including conda hoomd-4 installations or other things, all hoomd4 source code and installed things in your programs folder, all azplugins etc. Having leftovers can cause all kinds of illogical/odd errors, so make sure to check carefully, especially in your conda folders and environment, etc. maybe also in your entire system (i.e global install folders), check that there are no odd paths in your PYTHONPATH variable etc. 
* in your (clean) programs folder: 
```bash 
git clone --recursive https://github.com/glotzerlab/hoomd-blue
```
This should get you version 4.8.0.
Then do (in your programs folder, do not go anywhere else!):
```bash 
cmake -B build/hoomd -S hoomd-blue -DCMAKE_INSTALL_PREFIX=/projects/statt/statt/installation_test/programs/hoomd-4.8.0 -DENABLE_GPU=ON 
```
no need to generate any of these folders, cmake will create them for you. It should tell you: 

```
> -- The C compiler identification is GNU 11.2.0
> -- The CXX compiler identification is GNU 11.2.0
> -- Detecting C compiler ABI info
> -- Detecting C compiler ABI info - done
> -- Check for working C compiler: /usr/local/gcc/11.2.0/bin/gcc - skipped
> -- Detecting C compile features
> -- Detecting C compile features - done
> -- Detecting CXX compiler ABI info
> -- Detecting CXX compiler ABI info - done
> -- Check for working CXX compiler: /usr/local/gcc/11.2.0/bin/c++ - skipped
> -- Detecting CXX compile features
> -- Detecting CXX compile features - done
> -- Configuring HOOMD v4.8.0-9-g1d850c8
> -- Setting build type to 'Release' as none was specified.
> -- The CUDA compiler identification is NVIDIA 11.8.89
> -- Detecting CUDA compiler ABI info
> -- Detecting CUDA compiler ABI info - done
> -- Check for working CUDA compiler: /usr/local/cuda/11.8/bin/nvcc - skipped
> -- Detecting CUDA compile features
> -- Detecting CUDA compile features - done
> -- Found cudart: /usr/local/cuda/11.8/lib64/libcudart.so
> -- Found cufft: /usr/local/cuda/11.8/lib64/libcufft.so
> -- Found cusolver: /usr/local/cuda/11.8/lib64/libcusolver.so
> -- Found cusparse: /usr/local/cuda/11.8/lib64/libcusparse.so
> -- Found compute-sanitizer: /usr/local/cuda/11.8/bin/compute-sanitizer
> -- Found CUDALibs: /usr/local/cuda/11.8/lib64/libcudart.so  
> -- Found Python: /projects/statt/software/conda/hoomd/bin/python3 (found version "3.10.0") found components: Interpreter Development Development.Module Development.Embed 
> -- Performing Test HAS_FLTO
> -- Performing Test HAS_FLTO - Success
> -- Found pybind11: /projects/statt/software/conda/hoomd/include (found version "2.12.0")
> -- Found pybind11: /projects/statt/software/conda/hoomd/share/cmake/pybind11 /projects/statt/software/conda/hoomd/include (version 2.12.0)
> -- Installing hoomd python module to: /projects/statt/statt/installation_test/programs/hoomd-4.8.0/hoomd
> -- Found eigen: /projects/statt/software/conda/hoomd/share/eigen3/cmake /projects/statt/software/conda/hoomd/include/eigen3 (version 3.3.7)
> -- Found plugin: example_plugins/pair_plugin
> -- Found plugin: example_plugins/updater_plugin
> -- Found plugin: example_plugins/shape_plugin
>-- Configuring done (11.6s)
> -- Generating done (1.8s)
> -- Build files have been written to: /projects/statt/statt/installation_test/programs/build/hoomd
```

As you can see this is on the cluster (with modules "1) anaconda/2023-Mar/3   2) gcc/11.2.0            3) cuda/11.8             4) cmake/3.26.3" and conda environment `/projects/statt/software/conda/hoomd`. 
Your programs folder now should have a "hoomd" folder and a "build" folder. 
Now execute (still IN your programs folder): 
```bash
cmake --build build/hoomd -j4 
``` 
Make sure you see some GPU files (e.g. files with *GPU.cu.o endings) being compiled if you build with GPU etc. Wait until this is finished, make sure it installed to the correct location (in your programs folder!). While you wait for this to complete, create a small test simulation to check that hoomd-4.8.0 is working once it is installed.  
Then execute (still IN your programs folder): 
```
cmake --install build/hoomd 
```
It should say lots of `Installing: /projects/statt/statt/installation_test/programs/hoomd-4.8.0.....`. Your programs folder now should have
a new `hoomd-4.8.0` folder.  
Now test that this hoomd installation works. 


After that, do (still in programs folder):
```bash 
git clone https://github.com/stattlab/azplugins.git
cd azplugins 
git checkout azplugins-v1 
git pull 
cd .. 
```
Then do (in the programs folder): 
```
cmake -B build/azplugins -S azplugins -DHOOMD_DIR=/projects/statt/statt/installation_test/programs/hoomd-4.8.0/lib64/cmake/hoomd/
```
Note how the flag `HOOMD_DIR` is slightly different to compiling hoomd, a "lib64/cmake/hoomd/" was added. It might also be called "lib/cmake/hoomd/" instead. It should then say

```
> -- The C compiler identification is GNU 11.2.0
> -- The CXX compiler identification is GNU 11.2.0
> -- Detecting C compiler ABI info
> -- Detecting C compiler ABI info - done
> -- Check for working C compiler: /usr/local/gcc/11.2.0/bin/gcc - skipped
> -- Detecting C compile features
> -- Detecting C compile features - done
> -- Detecting CXX compiler ABI info
> -- Detecting CXX compiler ABI info - done
> -- Check for working CXX compiler: /usr/local/gcc/11.2.0/bin/c++ - skipped
> -- Detecting CXX compile features
> -- Detecting CXX compile features - done
> -- Found Python: /projects/statt/software/conda/hoomd/bin/python3 (found version "3.10.0") found components: Interpreter Development Development.Module Development.Embed 
> -- Performing Test HAS_FLTO
> -- Performing Test HAS_FLTO - Success
> -- Found pybind11: /projects/statt/software/conda/hoomd/include (found version "2.12.0")
> -- Found pybind11: /projects/statt/software/conda/hoomd/share/cmake/pybind11 /projects/statt/software/conda/hoomd/include (version 2.12.0)
> -- Found eigen: /projects/statt/software/conda/hoomd/share/eigen3/cmake /projects/statt/software/conda/hoomd/include/eigen3 (version 3.3.7)
> -- The CUDA compiler identification is NVIDIA 11.8.89
> -- Detecting CUDA compiler ABI info
> -- Detecting CUDA compiler ABI info - done
> -- Check for working CUDA compiler: /usr/local/cuda/11.8/bin/nvcc - skipped
> -- Detecting CUDA compile features
> -- Detecting CUDA compile features - done
> -- Found cudart: /usr/local/cuda/11.8/lib64/libcudart.so
> -- Found cufft: /usr/local/cuda/11.8/lib64/libcufft.so
> -- Found cusolver: /usr/local/cuda/11.8/lib64/libcusolver.so
> -- Found cusparse: /usr/local/cuda/11.8/lib64/libcusparse.so
> -- Found compute-sanitizer: /usr/local/cuda/11.8/bin/compute-sanitizer
> -- Found CUDALibs: /usr/local/cuda/11.8/lib64/libcudart.so  
> -- Found HOOMD 4.8.0: /projects/statt/statt/installation_test/programs/hoomd-4.8.0/hoomd
> -- Configuring done (13.9s)
> -- Generating done (0.5s)
> -- Build files have been written to: /projects/statt/statt/installation_test/programs/build/azplugins
```
Note that it finds the CORRECT hoomd. 
Then execute: 
```
cmake --build build/azplugins -j4 
```
and finally:
```
cmake --install build/azplugins
```

If the installation is unsuccesful, check and make sure the same versions of C compilers, python, pybind and CUDA are identical for the 2 installations. Sometimes older versions might cause problems (i.e. using a different python module for the 2 installations).


Here, make sure it installs to the right directory: `-- Installing: /projects/statt/statt/installation_test/programs/hoomd-4.8.0/hoomd/azplugins`

Test by `import hoomd.azplugins`
or use this script:
```python 
import sys
sys.path.insert(0,"/projects/statt/statt/installation_test/programs/hoomd-4.8.0/")
import hoomd
import hoomd.azplugins

print(hoomd.version.version)
print(hoomd.version.compile_date)
print(hoomd.version.install_dir)
print(hoomd.version.build_dir)
print(hoomd.version.source_dir)                                   
```


# Installing on Delta 

Load the following modules (some of them are loaded by default)
```
gcc/11.4.0  
openmpi/4.1.6   
cuda/11.8.0   
cue-login-env/1.1  
slurm-env/0.1   
default-s11   
cudnn/8.9.0.131  
anaconda3_gpu/23.9.0 
``` 
Create a conda environment and install all hoomd prerequisites 
load that conda environment 
clone hoomd 
```
git clone --recursive https://github.com/glotzerlab/hoomd-blue.git 
cd hoomd-blue
git checkout v4.9.0
git submodule update --init 
```
then build and install hoomd 

```
cmake -B build -S . -DBUILD_HPMC=OFF -DBUILD_METAL=OFF -DENABLE_GPU=ON -DCUDA_ARCH_LIST=80
cd build/
make -j4 
make install 
```

