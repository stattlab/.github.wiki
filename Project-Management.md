###### Project Organizing {#project_organizing}

Have a folder for each project you are working on

Use subdirectories within the project to logically organize data,
binaries, etc. You should aim to not have a directory structure that is
too deep (many nested directories) or too wide (many files in a
directory).

Use README files to describe the project, scripts, code, code version
numbers used, dependencies, ...

Data should be self-describing. Put headers with comments (e.g. #) into
your data

Distinguish between input and output files (what can be deleted, what
needs to be in a backup? What is needed to reproduce the project?)

Make extensive use of documentation, comment your code/scripts

Don't use special characters \< \> : " / \\ \| ? \*, space in your
filenames (you never know what data you'll save/store/open where)

Workflow manager: Signac <https://docs.signac.io/en/latest/intro.html>

At the beginning, submit/track jobs manually - gives you idea of how to
manage your workflow

How to manage data in multiple spots (local desktop, cluster(s), ..)

Keep similar directory structure on each computer - local desktop,
cluster(s)...

Proposed directory for Project Organization:
