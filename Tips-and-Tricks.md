# Connecting VSCode to the cluster

Hate using vim (or vi) on the cluster?

Consider connecting your VScode app to the cluster!

Follow the instructions here (except the SSH Host Setup steps):
https://code.visualstudio.com/docs/remote/ssh

Using configuration keys can also eliminate the need to enter your ssh password every time you connect via this method (more on that on [this page](https://github.com/stattlab/.github/wiki/Accessing-Clusters-with-SSH))

### Resolver error: failed to install the vs code server

If you receive the above error when attempting to connect, then you have likely exceeded or near exceeded the storage quota on your home directory. To see what's taking up the space, use `du -d 1 -h` to see how much space your hidden and visible directories are taking. Clearing up this space and attempting again should work


