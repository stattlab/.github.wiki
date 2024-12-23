# Install Ubuntu on a new PC (not dual boot) 

Follow the [official installation guide ](https://ubuntu.com/tutorials/install-ubuntu-desktop#4-boot-from-usb-flash-drive). Use a stable version, usually one with even version number. You need a USB flash drive with about 12GB storage. This flash drive will be entirely reformatted.  

Once Ubuntu is installed successfully, install current Nvidia drivers. This is a critical step, and needs to be done correctly. With new Ubuntu, it might already be setup immediately. Check with `nvidia-smi`. The Cuda toolkit (i.e cuda compiler) still needs to be installed. 

Make a new user, using netid as username. 
Add second sudo user asgroup.  

Install essentials with
```
sudo apt update
sudo apt upgrade
sudo apt install build-essentials
```
Install Cuda toolkit following official Nvidia guidelines. 
Record GPU with `nvidia-smi`, mac address with `ip addr show`, CPU with `lscpu`
Install conda, create environment, then install hoomd prerequisites, freud, gsd, signac, git etc.  
Install hoomd into that environment.

