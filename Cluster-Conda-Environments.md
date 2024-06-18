# Setting up a Python Environment

A quick cheat sheet for common commands can be found [here](https://docs.conda.io/projects/conda/en/4.6.0/_downloads/52a95608c49671267e40c689e0bc00ca/conda-cheatsheet.pdf)

As a first time user of the campus cluster, a personal virtual environment is required to access the majority of python and conda functionality. The following code snippet creates and activates an environment, allowing one to make use of a lot of the campus cluster's functionality.

However, note that environments created in this way will be in the home directory, which generally only has enough space for one environment. See the section below on creating conda environments in the project folder.

```bash
module load anaconda/2022-May/3
init bash
conda create --name <environment_name_here>
conda activate <environment_name_here>
```

There is also a premade Statt lab conda environment with many of the packages hoomd requires. Activate via:

`conda activate /projects/statt/software/conda/hoomd`

**To deactivate** the most recently activated conda environment, call `conda deactivate`

# Creating Environments in the Projects Folder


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



