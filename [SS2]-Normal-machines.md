# Normal machines (`v1.0`)

This entry covers all Sextiary Sector 2 machines classified as normal machines. They all take one input item and process it into one or more output items of the same type.

Machines (command domain if different from name): Food Smokers (`FoodSmokers`), Freezer, Loom, Magic Furnace (`MagicFurnace`), Millstone, Pulverizer, Rolling Machine (`RollingMachine`), Sawmill, Spinning Machine (`SpinningMachine`) and Time Machine (`TimeMachine`).

* output: Output item(s). 
* input: Input item. Supports ore dictionary. Optional for remove, if given, output needs to be exact (item count).

```
mods.ss2.Millstone.add(output, input);
mods.ss2.Millstone.remove(output);
mods.ss2.Millstone.remove(output, input);
```

Example:
```
mods.ss2.Millstone.add(<minecraft:gravel>, <minecraft:cobblestone>);
mods.ss2.Millstone.remove(<minecraft:dye:15>);
mods.ss2.Millstone.remove(<minecraft:dye:15>*4, <minecraft:bone>);
```
