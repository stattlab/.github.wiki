###### How to implement a new feature in azplugins {#how_to_implement_a_new_feature_in_azplugins}

The first step should be to fully understand and to write down the
algorithm, both in terms of needed math an in pseudo-code. This can take
a while and it is worth trying to find other implementations, e.g. does
lammps have it implemented or some other code? Look at their
implementation carefully.

Then, think about what existing class in the HOOMD-blue [source
code](https://github.com/glotzerlab/hoomd-blue "wikilink") resembles the
algorithm/feature you\'d like to implement the closest. Common ones are:

` - potentials (pair, bond, angle, dihedral,..) Check `*`PairPotentials.h`*` or `*`BondPotentials.h`*`, ... for instructions on how to implement a new potential`\
` - integrators (langevin, brownian, sllod,..)`\
` - ...`

Once you have identified the closest existing thing, you need to start
implementing. First, either fork the azplugins and/or create a new
branch (see also [Git](coding:git "wikilink")). This will make sure that
while you are implementing, you are not meddling with other people, that
you are protected against mistakes, and have proper version control. In
any case, git gives you a way of safely implementing a new feature. Name
your new branch *feature/description_of_feature*.

So `<code Bash>`{=html}

git clone <https://github.com/astatt/azplugins.git> azplugins_fork cd
azplugins_fork git branch feature/pair_shortLJ git checkout
feature/pair_shortLJ

\<\\code\>

will put you on a new branch called *feature/pair_shortLJ*. Now, follow
the steps outlined in *PairPotentials.h*.

`- First, pick a Pair potential and copy all files associated with it. We will use `*`LJ124`*` as an example. `

##### Example: New Bond potential {#example_new_bond_potential}

For implementing a new bond potential, it is easiest to essentially copy
an existing one, renaming it and then changing the equations for the
force and energy calculations. In the following we will implement the
Morse bond potential by using the FENE potential as a starting point.

` * Make a new branch, name it feature/bond-potential-bondtype, where bondtyle is a short descriptive name of your new bond potential, i.e morse. `\
` * In the python file `*`bond.py`*` copy an existing bond class and rename it. Document the potential form and all parameters. Cite relevant sources. Think about invalid parameter choices, and other things to check for, ie. does a parameter need to be float? etc. Depending on how many parameters you have, use make_scalar4 or make_scalar3. The name of the C++ class should match the existing scheme and will be mirrored by the C++ code you will write next. `\
` * Find an existing BondEvaluator closest related to your new bond, e.g. `*`BondEvaluatorFENE.h`*`. Copy the file and rename it and the class to fit your new bond type. Also rename the include guards at the top and bottom of the file. `\
` * If your bond potential doesn't need 'Charge' or 'Diameters' of particles, you only need to change the function `*`DEVICE bool evalForceAndEnergy(Scalar& force_divr, Scalar& bond_eng)`*`. Implement the correct math for `*`force_divr`*` (force divided by distance) and bond_eng (energy)`\
` * Depending on the number of parameters in your bond potential you can use Scalar3 or Scalar4 for `*`typedef Scalar3 param_type;`*` to hold all parameters. If you need more than 4 parameters, see `*`BondEvaluatorFENEAsh24.h`*` for an example of a structure to hold more. `\
` * Add your new BondEvaluator header file to `*`BondPotentials.h`*\
` * Add a kernel driver to `*`BondPotentials.cu`*` by copy pasting an existing one and renaming it. `\
` * Export your bond potential in `*`module.cc`*` by copy pasting an existing one and renaming it.`\
` * Write a unit test for your new bond (test_bond_newname.py). Copy an existing one, for example `*`test-py/test_bond_fene.py`*`. You should test invalid/missing parameters, potential values at least at two sets of parameters/distances. Add your test case to ''test-py/CMakeLists.txt'.`\
` * `

```{=mediawiki}
{{tag>[coding]}}
```
