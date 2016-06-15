# Fluid machines (`v1.0`)

This entry covers all Sextiary Sector 2 machines classified as fluid machines. They all take one input item and process it into an output fluid and, optionally, one or more output items of the same type.

Machines (command domain if different from name): Extractor, Fluid Furnace (`FluidFurnace`) and Mana Squeezer (`ManaSqueezer`).

* outputFluid: Output fluid, including amount. 
* outputItem: Output item(s). Has to be given, but can be null. Optional for remove, see below.
* input: Input item. Supports ore dictionary. Optional for remove, if given, output needs to be exact (item and fluid amount).

```
mods.ss2.FluidFurnace.add(outputFluid, outputItem, input);
mods.ss2.FluidFurnace.remove(outputFluid);
mods.ss2.FluidFurnace.remove(outputFluid, outputItem, input);
```

Example:
```
mods.ss2.FluidFurnace.add(<liquid:water>*1000, null, <ore:plankWood>);
mods.ss2.FluidFurnace.add(<liquid:water>*100, <minecraft:dirt:1>, <minecraft:dirt>);
mods.ss2.Extractor.add(<liquid:lava>*10, null, <minecraft:obsidian>);
mods.ss2.FluidFurnace.remove(<liquid:sap>);
mods.ss2.FluidFurnace.remove(<liquid:gold>*1000, null, <minecraft:gold_ingot>);
```
