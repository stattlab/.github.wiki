# HOOMD-Blue precomiled from conda forge
If you just want to use generic pre-compiled hoomd of a specific version, you can do:

```bash 
module load anaconda3/2024.10
conda create -n <environment-name> # or you can use -p <environment-path>
conda activate <environment-name>
conda install hoomd=5.1.0
```
to install hoomd into your own conda environment. This will ONLY be a cpu version, as selecting a GPU version prompts conda to try to install cuda, which doesn't work (currently). You can force a GPU installation by doing this instead:
```bash 
export CONDA_OVERRIDE_CUDA="12.6" 
conda install "hoomd=5.1.0=*gpu*" "cuda-version=12.6" 
```
Not all versions are available in all combinations. But this way it is very easy and quick to get a default pre-compiled hoomd in your own enivironment. When running simulations, you MUST do
```bash 
module load cuda/12.6
conda activate <environment-name>
# submit your jobs 
sbatch submit.sh 
```

# Using HOOMD-BLUE with pre-compiled conda environments in shared project folder 

Antonia has made a couple of hoomd and azplugins conda environments that are pre-compiled on the cluster. If your project does not require major changes to Hoomd's fundamental operation, consider using these. [See this previous page](https://github.com/stattlab/.github/wiki/Campus-Cluster) for general information. To view these conda environments, you need to add the path to your conda. 

```bash 
module activate anaconda3/2024.10
```
Then edit your `~./condarc` file and add this path under `envs_dirs`: 

```bash
envs_dirs:
  - /projects/illinois/eng/matse/statt/software/conda
```
Then, when you execute `conda env list` it will show all available ones. Then simply activate with

```bash
 conda activate /projects/illinois/eng/matse/statt/software/conda/hoomd-5.0.1
```
The downside of this is that as soon as *anyone* is installing anything into any of these, the permissions break in an unfixable way. 

# Using modules 

A few modules for hoomd are also installed. To get started, you need to first create your conda environment
```bash 
module load anaconda3/2024.10
conda create -n <environment-name> # or you can use -p <environment-path>

module use /projects/illinois/eng/matse/statt/software/modules # this can be added to your ~/.bashrc 
module load hoomd/5.1.0 
conda activate <environment-name>  
``` 

Then you can use your environment to run jobs as usual: 
```bash 
module load hoomd/5.1.0 
conda activate <environment-name>  
sbatch submit.sh 
``` 
Note that there sometimes might be a funny dependency on which order you load the module and activate the conda environment, you can test and check by executing `whereis python` - that should include the conda environmemt path at the second spot, and NOT `/sw/apps/anaconda3/2024.10/bin/python`. This can be fixed by simply activating the base conda environment, and then reactivating the actual environment. 

# Setting up your own Conda Environment

A quick cheat sheet for common commands can be found [here](https://docs.conda.io/projects/conda/en/4.6.0/_downloads/52a95608c49671267e40c689e0bc00ca/conda-cheatsheet.pdf)

As a first time user of the campus cluster, a virtual environment is required to access the majority of python and conda functionality, while maintaining reproducibility. To approach this problem, there are three primary avenues listed in order of ease:
1. Use one of the conda environments Antonia made (see above)
2. Clone (and modify) one of Antonia's conda environments
3. Create your own conda environment from scratch

## 2. Clone (and Modify) one of Antonia's conda environments

If your project has software requirements unique among the group, you can consider making a clone of the conda environment, which gives you a jump on making an environment and allows for customization.

Look at the cheat sheet [here](https://docs.conda.io/projects/conda/en/4.6.0/_downloads/52a95608c49671267e40c689e0bc00ca/conda-cheatsheet.pdf) for brief instructions on cloning environments.

I also highly recommend looking at the instructions below for moving that conda environment to your projects folder.

## 3. Create Your Own Conda Environment From Scratch

The following code snippet creates and activates an environment. The environment will need to be re-activated whenever the user connects to the cluster.

However, note that environments created in this way will be in the home directory, which generally only has enough space for one environment. See the section below on creating conda environments in the project folder. 

Note: Check for new conda and cuda versions (`module avail`)

```bash
module load anaconda3/2024.10
module load cuda/12.6
init bash
conda create --name <environment_name_here>
conda activate <environment_name_here>

conda install conda install pybind11 eigen scipy numpy 
conda install -c conda-forge gsd freud signac signac-flow 

# only needed if you start from scatch, if not got to the source folder and do a "git pull" to update
git clone --recursive https://github.com/glotzerlab/hoomd-blue.git 
cd hoomd-blue 
git checkout v<version-number-here>

#if you have compiled before, do a "rm -rf build/*" to remove old files, especially if experiencing issues
cmake -B build/ -S .  -DBUILD_HPMC=OFF -DBUILD_METAL=OFF -DENABLE_GPU=ON -DENABLE_MPI=OFF  
(potentially needed: git submodule update --init) 

cd build/
make -j4 
make install 

```

To add azplugins, also execute: 

TODO

# General Conda Instructions

**To deactivate** the most recently activated conda environment, call `conda deactivate`

## Creating Environments in the Projects Folder

Since the 5GB of space on the home folder only really has enough space for one conda environment (two if they're small), you may find yourself out of space for a second conda environment. You'll know this happens to you if you get a 'Disk quota exceeded' error when either creating a new conda environment or adding another package to an existing conda environment.

To this end, you can put conda environments you don't have the space for in the projects folder!
Simply add either the `--prefix` or `--name` option to the `conda create` command:
```bash
conda create --prefix /projects/statt/bj21/myHoomd4Conda
```
Since this new directory will be outside of the default environment directory, you will have to pass the whole path name to activate the new environment (similar to Antonia's premade environment)

There are some things you can do to make this more convenient, but they are not strictly necessary, so I've put them on a separate page [here](https://github.com/stattlab/.github/wiki/Conda-Default-Environment-and-Package-Directories)

# Common Problems with Using Conda Environments and Modules
If your calls to python use a different python version than the one called, you may face a similar issue to the one I (Brandon) faced.
I think you'll most likely observe this when calls to python scripts fail early with a ModuleNotFoundError, despite you having the package in the active conda environment.

Generally speaking, the problem was due to a strange modification to the $PATH variable when trying to use a conda environment in combination with an anaconda module on the cluster.

In short, when an anaconda module is active (like the one loaded with the hoomd modules), the path to its python is always chosen over the conda environment's python, as it is placed first in the $PATH. The conda environment's python path gets placed in the middle of the path, so changing the order of module activation and environment activation doesn't change anything:

![image](https://github.com/stattlab/.github/assets/36284069/0040e7ac-e378-4417-af72-f1b3127681bd)

### To fix:

1. Simply activate the desired environments and load the desired modules.
2. Check which python path it will use with the command `which python`
3. Unload the offending anaconda module
4. Double check that the python path belongs to the environment you activated with `which python`

![image](https://github.com/stattlab/.github/assets/36284069/5a5f19b6-e518-4000-a9a9-3704ea2b2658)



