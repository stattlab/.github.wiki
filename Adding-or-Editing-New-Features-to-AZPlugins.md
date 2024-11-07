# How to implement a new feature in azplugins  
Note: the instructions were made for previous 0.xx versions of Azplugins. While a lot of the process is similar, the file structure and names will differ.

The first step should be to fully understand and to write down the
algorithm, both in terms of needed math an in pseudo-code. This can take
a while and it is worth trying to find other implementations, e.g. does
lammps have it implemented or some other code? Look at their
implementation carefully.

Then, think about what existing class in the HOOMD-blue [source
code](https://github.com/glotzerlab/hoomd-blue) resembles the
algorithm/feature you'd like to implement the closest. Common ones are:

* potentials (pair, bond, angle, dihedral,..) Check `PairPotentials.h` or `BondPotentials.h`, ... for instructions on how to implement a new potential 
* integrators (langevin, brownian, sllod,..) 
* ...

Once you have identified the closest existing thing, you need to start
implementing. First, either fork the azplugins and/or create a new
branch (see also [Git](coding:git)). This will make sure that
while you are implementing, you are not meddling with other people, that
you are protected against mistakes, and have proper version control. In
any case, git gives you a way of safely implementing a new feature. Name
your new branch *feature/description_of_feature*.

So,

``` bash
git clone https://github.com/astatt/azplugins.git azplugins_fork
cd azplugins_fork 
git branch feature/pair_shortLJ
git checkout feature/pair_shortLJ
```

will put you on a new branch called 'feature/pair_shortLJ'. Now, follow
the steps outlined in 'PairPotentials.h'.

First, pick a Pair potential and copy all files associated with it. We will use `LJ124` as an example.

## Example: New Bond potential  

For implementing a new bond potential, it is easiest to essentially copy
an existing one, renaming it and then changing the equations for the
force and energy calculations. In the following we will implement the
Morse bond potential by using the FENE potential as a starting point.

1. Make a new branch, name it feature/bond-potential-bondtype, where bondtype is a short descriptive name of your new bond potential, i.e morse.
2. In the python file `bond.py` copy an existing bond class and rename it. Document the potential form and all parameters. Cite relevant sources. Think about invalid parameter choices, and other things to check for, ie. does a parameter need to be float? etc. Depending on how many parameters you have, use make_scalar4 or make_scalar3. The name of the C++ class should match the existing scheme and will be mirrored by the C++ code you will write next.  
3. Find an existing BondEvaluator closest related to your new bond, e.g. `BondEvaluatorFENE.h`. Copy the file and rename it and the class to fit your new bond type. Also rename the include guards at the top and bottom of the file.
4. If your bond potential doesn't need 'Charge' or 'Diameters' of particles, you only need to change the function `DEVICE bool evalForceAndEnergy(Scalar& force_divr, Scalar& bond_eng)`.
Implement the correct math for `*`force_divr`*` (force divided by distance) and bond_eng (energy) 
5. Depending on the number of parameters in your bond potential you can use Scalar3 or Scalar4 for `typedef Scalar3 param_type;` to hold all parameters. If you need more than 4 parameters, see `BondEvaluatorFENEAsh24.h` for an example of a structure to hold more.  
6. Add your new BondEvaluator header file to `BondPotentials.h`
7. Add a kernel driver to `BondPotentials.cu` by copy-pasting an existing one and renaming it.  
8. Export your bond potential in `module.cc` by copy-pasting an existing one and renaming it. 
9. Write a unit test for your new bond (test_bond_newname.py). Copy an existing one, for example `test-py/test_bond_fene.py`.
You should test invalid/missing parameters and potential values at least at two sets of parameters/distances.
Add your test case to `test-py/CMakeLists.txt`. 

# Making Pull Requests (PRs)
Once you feel you are done writing code and committing changes, the next step is to make a pull request. PRs are formal requests for to the managers of the main branch to pull the changes made in another branch. To pull to the Statt lab branch is straightforward since we manage it, but before pulling to the azplugins main managed by Michael Howard (mphoward), the steps below must be followed.

3 steps below. Ask Brandon for clarification

### 1) Run all pytests

Run the following command in the hoomd installation directory with azplugins built internally. You'll know it's the correct directory if it has only the `lib` and `hoomd` directories inside, and the `/hoomd/aplugins` exists

```bash
python -m pytest --pyargs hoomd.azplugins -vv
```

### 2) Build the docs locally to make sure it looks good
```bash
#install prerequisites (there may be more)
pip install sphinx-copybutton
pip install furo
```
While in the azplugins/docs/ folder, call `make html`
if you have errors regarding module not found, you'll have to add the path to the hoomd installation with the azplugins you built to the PYTHONPATH using export.

This will generate a lot of files, but the one we are interested in is `_build/html/index.html`.
by calling `open _build/html/index.html`

### 3) Run pre-commit on all files
Installation instructions here: https://pre-commit.com/
The configuration file should already exist, so the creation step can be skipped
*Note: installation must be done with pip **NOT CONDA**

Pre-commit will then either tell you what parts of your code need to be changed to be aligned with the standard azplugins uses, or automatically make simple changes according to that standard (removing trailing whitespace for example)