# newgrp: failed to crypt password with previous salt: Invalid argument

## Description:
Occasionally when trying to login to the cluster, you will be prompted for a "Password". Regardless of what you type, you will receive this error, and denied access.

![image](https://github.com/stattlab/.github/assets/36284069/420b34c7-7639-4d58-86b8-581179f47130)

## Solution:
*Note: The following was copy-pasted from Weddie Jackson, a support person for the NCSA cluster

This behavior can happen when the group ownership of your home directory is set to a linux group that is not or no longer an active group for accessing the Campus Cluster or your group membership from the group has been deactivated.

Usually to resolve this behavior, you can just set the group ownership of your home directory to an active linux group that you are a member of.

The following steps will pass commands through your ssh connection to the Campus Cluster. (You are essentially running commands on the Campus Cluster without logging in and sitting at a Campus Cluster command prompt.  You will still see all of the output of the commands on your local machine). 

Note: In the commands below you are only replacing the values indicated in the steps, everything else is just as it appears.

### Step 1

From your local machine's "command line"/"terminal" can you try running the following command (as shown below):

```bash
ssh <NetID>@cc-login.campuscluster.illinois.edu "date; hostname -f; ls -ld ~/; /projects/consult/cc.users/tools/my.groups"
```

where <NetID> is your actual campus NetID.  You will be prompted for your password just as you would if when you normally login to Campus Cluster.  After you enter your NetID password,  these 4 commands below
```bash
    date
    hostname -f
    ls -ld ~/
    /projects/consult/cc.users/tools/my.groups
```
will be executed on the Campus Cluster and the output will show on your local machine.

The last command should list the active linux groups that you are a member of.  If there is more than one, you can pick one to use in the next command below. I (Brandon) recommend the "statt" group.

### Step 2

Again, from your local machine "command line"/"terminal" try running the following command (as shown below):

```bash
ssh <NetID>@cc-login.campuscluster.illinois.edu "date; hostname -f; ls -ld ~/; chown :<GROUP_NAME> ~/; ls -ld ~/"
```

where <NetID> is your actual campus NetID and <GROUP_NAME> is the actual linux group name that you want to use as your default group.  (Again, you will see output from the command above on your local machine.)

### Step 3

Now try logging in as you normally would.