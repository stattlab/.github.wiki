
Normally, the default locations for conda environments and packages are:
- users/user/.conda/envs
- users/user/.conda/pkgs

We can add to these locations by changing the ~/.condarc file to something like this:
```
envs_dirs:
   - /projects/statt/bj21/my-envs
   - /opt/anaconda/envs
pkgs_dirs:
   - /projects/statt/bj21/my-pkgs
   - /opt/anaconda/pkgs
```