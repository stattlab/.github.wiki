# First

The terminal, bash, or shell has been around for a long time. It is a powerful tool that allows people to do complex things with just a few keystrokes. More importantly, it helps you combine existing programs in new ways and automate repetitive tasks so you aren’t typing the same things over and over again. Use of the terminal is fundamental to using a wide range of other powerful tools and computing resources (including “high-performance computing” supercomputers).

On a mac and or ubuntu, the command line tool is called 'Terminal' On mac: go to the launchpad and type 'terminal' to find it. On ubuntu: go to 'show applications' and type 'terminal' to find it or press Ctrl+Alt+T. Windows has a terminal too, called 'PowerShell'. Don't use it unless absolutely necessary, it's weird.

Carefully go through one of the tutorials linked in the last section, either [this](https://swcarpentry.github.io/shell-novice/) or [this](http://evomics.org/learning/unix-tutorial/) one and try it out for yourself as you go.

The terminal has 'tab' completion, meaning you can start typing a command and hit 'tab' and it will try to complete it for you, which is very useful for file/folder names. You can use the 'up/down-arrows' for last commands, or ``Ctrl + R`` to search in previous commands.

All commands and tools have manuals, you can read them by typing ``man <command-name>``. Also, all of them have a short help on how to use them, use ``<command-name> -h`` to access it. All of the commands/programs/tools in the terminal can be put together into scripts, so called 'bash-scripts'. The usual convention is use the file ending '.sh' for those scripts.

# Second 

You can also “chain” different commands, by piping (``|``) one output into the next command, for example:

`ls . | grep .txt`

```python 
code
for i in k:
   print(i)
```

``ls .`` displays all files in the current (``.``) directory. This output is taken and given to ``grep``, which does pattern matching and only displays all files ending in ``.txt``. 