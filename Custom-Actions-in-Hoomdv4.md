In Hoomd 4.0, **custom actions** were introduced as a means of providing much more versatility, in a standardized, and intentional manner via Python. These code snippets go in your normal python scripts executed to run simulations. There are also custom filters and custom box variants!

The hoomd documentation already provides a fantastic and succinct explanation of what custom actions are and how to implement them here: [https://hoomd-blue.readthedocs.io/en/latest/tutorial/04-Custom-Actions-In-Python/00-index.html](https://hoomd-blue.readthedocs.io/en/latest/tutorial/04-Custom-Actions-In-Python/00-index.html)

This page is intended to document any notes, pitfalls, or details **not** in the original tutorial, and summarize a little bit.

For example/basic scripts, follow this link: [https://github.com/stattlab/hoomd_simulation_scripts](https://github.com/stattlab/hoomd_simulation_scripts)
One nearly copies the tutorial in Hoomd's documentation, while the other shows an example of modifying the simulation state during runtime.

# Steps to add a custom Action:
## 1) Define the Custom Actions
There are 3 categories of custom actions:
1. Updaters - Modifies the simulation state (with some limits) (This requires the definition of an attach function)
2. Writers  - Writes out non-default properties
3. Tuners   - Modifies object attributes

```python
class PrintTimestep(hoomd.custom.Action):
    def act(self.timestep):
        print(timestep)
```

Custom Actions are defined as subclasses of hoomd.custom.Action

The act function is called according to the trigger passed (see Custom operators)

The act function must be defined, with timestep passed as an argument

To use, make an object using the constructor:
`custom_action = PrintTimestep()`

## 2) Define the Custom Operator
Depending on which of the 3 categories of action you are defining the operator for, there are different custom operators to add

The custom operator interfaces the custom action to the simulation, deciding the parameters with which the action is run and the frequency

```python
# For a custom writer action
custom_op = hoomd.write.CustomWriter(action=custom_action_object, trigger=...<whatever trigger you'd like>...)
```

## 3) Add the custom operator
Much like how hoomd 4 has operators added to the simulation, the custom operator for the custom action must be added. 


```python
# For a custom writer action
simulation.operations.writers.append(custom_op)
```

