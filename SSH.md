
Remote connection to computers. 

## Connect to a remote desktop (or cluster) via ssh  

For connections to desktops inside of the University of Illinois
network, VPN needs to be enabled and working. Follow the instructions
[here](https://techservices.illinois.edu/services/virtual-private-networking-vpn/download-and-set-up-the-vpn-client ).

Once that is working, a connection to the campuscluster can be established in
the terminal via ssh:

`ssh ``<username>``@``golubh1.campuscluster.illinois.edu`

You can also access ssh using golubh2,3,4,5.

If you want to connect to a remote computer, you can use : 

`ssh ``<username>`{=html}@`<computer-name>`

There will be a prompt to add this computer to the \'list of known
hosts\', hit enter or type \'yes\'. Then you need to provide your
username\'s password. You can follow these
[instructions](https://superuser.com/questions/8077/how-do-i-set-up-ssh-so-i-dont-have-to-type-my-password )
to set up ssh-keys such that you don\'t have to type the password every
time when you connect.

If you look closely, the terminal prompt should change to the new
computer: *`<username>`{=html}@`<computer-name>`{=html}:\~\$*. Now you
can use this terminal like any other terminal, except for no GUI. You
can try \'x-forwarding\', see
[here](https://unix.stackexchange.com/questions/12755/how-to-forward-x-over-ssh-to-run-graphics-applications-remotely )
but it might be unstable/glitchy.

## Copy data from/to the remote computer  

Use either
[scp](http://manpages.ubuntu.com/manpages/trusty/man1/scp.1.html )
or
[rsync](http://manpages.ubuntu.com/manpages/trusty/man1/rsync.1.html ).

Otherwise, globus is a good solution to transfer data from and to the campus cluster directory available to us, or to and from your local system.

For example, if you are logged in or sitting in front of a computer with
hostname cat and your username is nova, and you want to transfer files
to a remote computer with hostname dog and your username on that machine
is marley:
`nova@cat:~$ rsync -avr ``<path-to-files/folders>`{=html}` marley@dog:``<destination-directory>`{=html}

where the options \'-avr\' are a combination of:

- -v : verbose 
- -r : copies data recursively (but don’t preserve timestamps and permission while transferring data 
- -a : archive mode, archive mode allows copying files recursively and it also preserves symbolic links, file permissions, user & group ownerships and timestamps`

The same works if you want to copy files from dog to cat:
`nova@cat:~$ rsync -avr marley@dog:``<path-to-files/folders>`{=html}` ``<destination-directory>`{=html}

You will be asked to type your password for the user \'marley\' in
either case.

Rsync works if your computer has a fixed ip-address, so in most
use-cases it is going to be more convenient to execute the \'rsync\'
command on your laptop (e.g. laptop=cat in the above example) if a
laptop is involved. If both computers have a fixed ip-address, \'rsync\'
works in both ways.

===== Run a simulation or other long code over ssh ====

Usually, all processes are killed if the terminal they were executed
from is closed/killed. This can be disadvantageous when a simulation or
other long code is executed over ssh because a disconnect in vpn/ssh can
accidentally kill the running process/simulation, or closing the
terminal of the local computer will kill the running process. To avoid
this, there are multiple ways of detaching or disowning the running
process so that the terminal can be safely closed or disconnected.

### Option 1: nohup  

`nohup long-running-command &` Output which would normally go to the
terminal, e.g. stdout goes into a file called *nohup.log*. Read more
about nohup [here](https://ss64.com/bash/nohup.html ).

### Option 2: bg + disown  

`./long-running-command &> output.log Ctrl+Z bg disown -h`

This puts already running tasks/processes into the \"background\".
Execute the process, then hit *Ctrl+Z* to suspend the task, then execute
*bg* to put your most recent suspended task to background, allowing it
to continue running. *Disown* will keep the process running after you
log out. The -h flag prevents hangup. It is useful to re-direct the
stdout and/or stderr to a file for this: *./long-running-command &\>
output.log*, otherwise output is lost. Read more
[here](https://www.linuxnix.com/11-fc-bg-jobs-commands-know/ ).

WARNING : If you are disowning a bash script starting with *mpirun*,
CTRL-Z will stop it. Put *sleep 30* at the beginning and do the steps
above in 30 seconds.

### Option 3: screen  


Ssh into your remote computer. Type *screen*. You can name different
sessions by using *screen -S `<name>`{=html}*. Then start the process
you want. Press *Ctrl-A* then *Ctrl-D.* This will \"detach\" your screen
session but leave your processes running. You can now log out of the
remote computer. If you want to come back later, log on again and type
*screen -r* This will \"resume\" your screen session, and you can see
the output of your process. Read more
[here](http://manpages.ubuntu.com/manpages/xenial/en/man1/screen.1.html )
and
[here](https://www.howtogeek.com/howto/ubuntu/keep-your-ssh-session-running-when-you-disconnect/ ).

## Connect to SSH Campuscluster through Visual Studio

Connecting Visual Studio Code (VS Code) to a remote server via SSH (using the "Remote - SSH" extension) offers some advantages, particularly if you're working with code and data on remote clusters, such as:

* You can open and edit files stored on the remote server directly in VS Code, as if they were on your local machine.
* If you’re working on a cluster or HPC system, you can submit jobs, monitor queues, and interact with the job scheduler (like SLURM) directly from VS Code
* You can test on the interactive nodes of the campuscluster a job for submission to run locally, before submitting the work on the queue to run on GPUs. This is convenient to test simulation files that might have errors or warnings.

====== How to Connect VS Code to a Remote Server using SSH =====

Follow these steps to connect Visual Studio Code to a remote server using the Remote - SSH extension:

Install the Remote - SSH Extension

* Open VS Code.
Go to the Extensions view (View > Extensions or press Ctrl+Shift+X).
Search for Remote - SSH and click Install.

* Open the Remote - SSH Command

Open the Command Palette (F1 or Ctrl+Shift+P).
Type Remote-SSH: Connect to Host… and select this command.

* Add Your SSH Host

If this is your first time connecting to the server, you’ll need to add its SSH configuration.
In the prompt, enter your SSH address in the format user@hostname (e.g., user@remote.server.com).
VS Code will ask where to save this configuration (e.g., ~/.ssh/config). Select this option to store it for future connections.

* Connect to the Remote Host

After adding the host, select it from the list to connect.
Enter your SSH password or passphrase if prompted (use an SSH key for automatic login if preferred).

* Set Up Your Workspace

Once connected, VS Code will prompt you to open a folder on the remote server.
Navigate to the desired directory on the server and open it as your workspace.

* Use the Integrated Terminal

Use the Terminal tab in VS Code to open an integrated terminal, which will run commands directly on the remote server.

* Start Coding!

You can now create, edit, run, and manage files on the remote server as if they were local. Changes are saved directly on the server.
