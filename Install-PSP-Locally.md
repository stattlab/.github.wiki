# Background

Polymer Structure Predictor is a convenient python package, which allows users to generate initial atomistic configurations of amorphous polymer materials. The paper discussing the package and the workflow it enables is published [here](https://doi.org/10.1021/acs.jctc.2c00022)

# Installing Polymer Structure Predictor (PSP)

### Important Notes

* To compile packmol, you may need to install gfortran: `sudo apt install gfortran`
* You may need to downgrade joblib: `conda install joblib=1.2.0`
* The instructions below do not include installation of networkx, tqdm, tabulate, and pandas. `conda install networkx tqdm tabulate pandas=1.3.5`
* When installing Pysimm, you may need to run the accompanying `complete_install.py` file
* There are a lot of environmental variables that are set. Remember to restart your terminal session if you set these environmental variables in your `.bashrc` file.

### Installation instructions

To install PSP, refer to [the GitHub page](https://github.com/Ramprasad-Group/PSP/tree/master). If the installation instructions are difficult to follow, the [Colab notebook](https://github.com/Ramprasad-Group/PSP/tree/master/Colab_notebook) provided on GitHub can be very helpful for reference. 

Notes:
* The commands with `!` prepended are meant to be executed in the terminal, not python code.
* obabel is a package meant for interconversion of topology file types, so its use is not technically strictly required in the context of visualization if you choose to use something other than py3Dmol.


There is also a [user manual](https://github.com/Ramprasad-Group/PSP/blob/master/documentation/PSP_user_manual.pdf) on the GitHub, which goes into more detail on how to use it yourself.
