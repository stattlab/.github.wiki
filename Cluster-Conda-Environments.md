# Setting up a Python Environment

As a first time user of the campus cluster, a personal virtual environment is required to access the majority of python and conda functionality. The following code snippet creates and activates the environment, allowing one to make use of a lot of the campus cluster's functionality.

```bash
module load anaconda/2022-May/3
init bash
conda create --name <environment_name_here>
conda activate <environment_name_here>
```

There is also a premade conda environment with many of the packages hoomd requires. Activate via:

`conda activate /projects/statt/software/conda/hoomd`