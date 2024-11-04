###### New sudo user in Ubuntu  

```bash
sudo useradd -m <username> 
sudo usermod -a -G sudo <username>
sudo passwd <username> 
sudo -u <username> -s
```