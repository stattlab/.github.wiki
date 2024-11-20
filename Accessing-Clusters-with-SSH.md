SSH stands for Secure SHell, and allows users to connect securely to another computer over an unsecured network. The vast majority of the time, we will use `ssh` as a command to allow us to connect to campus computational resources.

# How to Log in
```bash
ssh <username>@cc-login.campuscluster.illinois.edu
```
Here, `<username>` is your University NetID, so whatever is in front of your official university email address, e.g. `<username>@illinois.edu`. Your password is also your university password.

## Shortcuts

### Aliasing
If the command above is as annoying to type to you as it is me, I recommend creating an alias for the whole thing

### Skipping Your Password
Every time you use `ssh`, you will be prompted to enter your netID password, which can get very tedious when using commands such as `rsync`, `diff`, etc., to communicate with the cluster. To avoid this tedious step, you can set up an SSH key-based authentication, which allows you to authorize logins to your account from your chosen device. This is done using ssh key pairs, one of which goes on the cluster, and the other on your personal device.

1. Generate your pair of ssh keys:
```bash
ssh-keygen -t rsa
```
This command will then prompt you for a file location to save the keys. Leave it empty to choose a default location.
The system will then prompt you to set a passphrase. Leaving it empty enables password-less access.

2. Copy the public key to the cluster:
```bash
ssh-copy-id <username>@cc-login.campuscluster.illinois.edu
```

This command copies one of the two keys you generated (the public one) to the cluster's file of authorized keys.
As with any time you write or read from the cluster you will need your NetID password, but if all goes well, this will be the last time!

If `ssh-copy-id` is not available for any reason, follow the alternate steps below:
First, check if ssh-agent is running. On most Linux systems, it is typically initialized on startup but if not, use 
```bash
eval $(ssh-agent)
```
Then, add the private key you generated to ssh-agent.
```bash
ssh-add ~/.ssh/id_rsa
```
*If you specified different argument in the first step, or a different file location, the argument to this command will be slightly different.




If none of that works, try manually copy your public key:

First, use code below to print your public key and copy that. 
```bash
cat ~/.ssh/id_rsa.pub
```
You should get something starting with "ssh-rsa AAAAB3" and ending with your email as identifier.

Append the key you just copied to ~/.ssh/authorized_keys on the cluster:
bash
```
echo "your-public-key" >> ~/.ssh/authorized_keys
```

Since ssh-agent manages your private key, you may or may not need to redo the `ssh-copy-id` command to copy the public key to the cluster. You can test this simply by attempting to log in to the cluster as usual.

*Note: Do not blindly accept "changed keys" notifications, as they may be a sign of man-in-the-middle attacks. Be smart and check if this is something the cluster is doing themselves.

Sources for [keygen](https://www.ssh.com/academy/ssh/keygen#what-is-ssh-keygen?) and [ssh-agent](https://www.ssh.com/academy/ssh/agent)





