###### Python

We will do most of our every day coding in Python, because it is very
versatile and easy. It is very important to improve your python skills
for this reason.

First, pick one (or more) of the tutorials and go over it. Look at
different ones to figure out which one appeals to your learning style
the most. Don\'t worry if you don\'t get everything or you don\'t
complete everything. Most more advanced skills will come when you use
python more and more for your research.

###### Tutorials

=

- [ Official tutorial](https://docs.python.org/3/tutorial/ "wikilink")\
- [ Software carpentry tutorial](https://v4.software-carpentry.org/python/ "wikilink")\
- [ Learn python the hard way](https://learntocodetogether.com/learn-python-the-hard-way-free-ebook-download/ "wikilink")\
- [ Google's python tutorial](https://developers.google.com/edu/python/ "wikilink")\
- [ Non-programmer's introduction to python](https://en.wikibooks.org/wiki/Non-Programmer%27s_Tutorial_for_Python_3/Hello,_World "wikilink")\
- From the University of Helsinki : [https://programming-23.mooc.fi/](https://programming-23.mooc.fi/)\
- (there are many, many more. Just google 'python tutorial')`

====== Useful Python packages ===== Install packages using *pip* or
*conda* (Andaconda, miniconda).

- [math](https://docs.python.org/3/library/math.html "wikilink")\
- [matplotlib](https://matplotlib.org/ "wikilink")` ([Tutorial 1](https://www.datacamp.com/community/tutorials/matplotlib-tutorial-python#gs.XONX1Os "wikilink")`, [Tutorial 2](https://github.com/rougier/matplotlib-tutorial "wikilink")`, [Tutorial 3](https://pbpython.com/effective-matplotlib.html "wikilink")`) Also see [Make plots](simulation:data_plot_images "wikilink")`. 
- [NumPy](https://numpy.org/ "wikilink")` ([Tutorial](https://realpython.com/numpy-tutorial/ "wikilink")`) 
- [scikit-learn](https://scikit-learn.org/stable/ "wikilink")` ([Machine Learning in Python tutorial](http://amueller.github.io/sklearn_tutorial/#/3 "wikilink")`, Clustering,..)  
- [SciPy](https://www.scipy.org/ "wikilink")\
- [argparse](https://docs.python.org/3/library/argparse.html "wikilink")\
- [freud](https://freud.readthedocs.io/en/latest/ "wikilink")\
- [signac](https://docs.signac.io/en/latest/ "wikilink")` `

###### Useful links  

- [ Style guide](https://www.python.org/dev/peps/pep-0008/ "wikilink")`, also [| Google style guide](https://google.github.io/styleguide/pyguide.html "wikilink")\
- [Think Python: How to Think Like a Computer Scientist](https://www.greenteapress.com/thinkpython/thinkpython.html "wikilink")\
- [ Automate the Boring Stuff with Python](https://automatetheboringstuff.com/ "wikilink")

###### General tips  

- avoid “spaghetti” code with lots of nested loops and long code. If that happens, I try to reorganize into functions/classes so that I can actually see what the algorithm is doing and it looks more simple 
- use packages once you know what you want to calculate, otherwise you might end up using packages as “black” boxes. Good ones to look into: freud, mdanalysis, scipy, numpy, networkx,... 
- copying code from other sources it totally fine, but make sure to rename/clean up such that it is consistent 
- avoid global variables at all costs. they are just going to confuse everything in python. variable names should be unique and descriptive 
- use general idea that one piece of code should only be in one spot of your script. think of it in “units” (related to unit testing) a function should do one thing with well-defined input and output. I.e., if you calculate distances with pbc, don’t copy paste the equations all over the place, instead write a function or class. this means if you need to fix something or change it, you only need to change it in one spot. it also means the code is shorter and more readable. It also means you can test the functions independently to make sure they do work properly (unit testing) 
- be consistent with naming schemes. Ie I do “velocity_x” not VelocityX or XVelocity,… and I always follow the same style 
- be super consistent with indentation 
- no trailing commas or other useless leftover stuff, clean up your code regularly to delete old comments/leftover lines.`

###### Useful snippets of code  

Find numbers (floats/ints) in a string: `<code>`{=html} import re
re.findall(r\"\[-+\]?(?:\\d\*\\.\*\\d+)\", \"Some string with some (5)
numbers in it, for example 14.2 or 3, +6.7 and 4.\")

1.  output: \[\'5\', \'14.2\', \'3\', \'+6.7\', \'4\'\]

`</code>`{=html}


###### Installation of Hoomd V.3. 

For Hoomd 3, pybind11 and eigen3 must be installed. You also need
python3.

Use command : `pip install pybind11 sudo port install eigen3`

To check version of python installed, use:

`python --version`

to find path where Python is installed.

====== Find all installed python versions =====

You can try: *whereis python* and *whereis python3* in the terminal.

On Mac `find / -name "*bin*python*" -perm +111 -type f`

On Linux `find / -executable -type f -name "*bin*python*"` This will
show you much more than you asked for, but will also contain all python
executables. On a mac, there are usually at least 3 or 4. Be careful to
distinguish */usr/bin/python3* from */usr/local/bin/python3*.

###### Python path 

Add this line to the *\~/.bash_profile* (on some systems also called
*\~/.profile* or *\~/.bashrc*) if hoomd-blue should be found by python
without specifying *sys.path* in scripts:
`export PYTHONPATH=~/programs/hoomd-2.6.0/:$PYTHONPATH` If you have
multiple versions of hoomd and you are changing back and forth, it might
be more convenient and more obvious if you specify the *sys.path* at the
top of each script explicitly:
`import sys sys.path.insert(0,"/data/programs/hoomd-2.8.0/") import hoomd`
