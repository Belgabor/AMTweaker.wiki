# Recipes

* Add a new or remove a existing recipe for the clay pan
* output: Resulting item when using a Minecraft wooden bowl, only supports a stack of one.
* jbowl_output (optional): Resulting item when using a Bamboo Mod bamboo bowl (v0.3a+, see below), only supports a stack of one.
* input: Source item, only supports a stack of one.
* texture: Texture to use for the pan contents. Currently only supports original textures (see assets/defeatedcrow/textures/blocks/contents_<*>.png, examples: "rice", "orange"). Uses rice if set to null.
* description: Text to describe the contents, shows up in the tooltip when a full pan is picked up.

```
mods.amt.Pan.addRecipe(output, input, texture, description);
mods.amt.Pan.addRecipe(output, jbowl_output, input, texture, description);
mods.amt.Pan.removeRecipe(output);
```

Examples:
```
mods.amt.Pan.addRecipe(<minecraft:stone>, <minecraft:cobblestone>, "orange", "This is weird...");
mods.amt.Pan.removeRecipe(<DCsAppleMilk:defeatedcrow.bowlBlock:3>);
```

# Heat sources

* You can register blocks as a heat source
* Action is not undoable, so /mt reload will not remove a scripted heat source and you will get a warning about stuck edits
* block: The block to register. The any metadata specifier is supported.

```
mods.amt.Pan.registerHeatSource(block);
```

Example:
```
mods.amt.Pan.registerHeatSource(<minecraft:sandstone>);
```


# Fondue recipes (`v1.0`)

* Allows you to add and remove fondue recipes and source transitions
* Use the `/mt amt soup` to list available soups/source types
* Input item supports ore dictionary entries (both for add and remove)
* output: Resulting item
* source: integer defining the source type
* input: Input item, note that removal is keyed to this!

```
mods.amt.Pan.addFondueRecipe(output, input, source);
mods.amt.Pan.removeFondueRecipe(input, source);
mods.amt.Pan.addFondueSource(input, source_before, source_after);
mods.amt.Pan.removeFondueSource(input, source_before);
```

Example:
```
mods.amt.Pan.addFondueRecipe(<minecraft:dirt>, <ore:ingotIron>, 3);
mods.amt.Pan.removeFondueRecipe(<ore:cropCassis>, 2);
mods.amt.Pan.addFondueSource(<minecraft:obsidian>, 0, 7);
mods.amt.Pan.removeFondueSource(<ore:bucketWater>, 0);
```

* As of `v1.0` the chocolate specific syntax (`v0.4a`) is deprecated:

```
mods.amt.Pan.addChocolateRecipe(output, input);
mods.amt.Pan.removeChocolateRecipe(input);
```

Example:
```
mods.amt.Pan.addChocolateRecipe(<DCsAppleMilk:defeatedcrow.chopsticks>, <ore:stickWood>);
mods.amt.Pan.removeChocolateRecipe(<ore:cropRice>);
```


# Bamboo bowl (`v0.3a`)

* You can add an item that is treated like a bamboo bowl for the pan.
* _Caveat_: You can only add, but not remove items. Adding an item will "stick", so you have to restart MineCraft to "unregister" one you added.
* _Caveat_: The item used is not remembered, so if there are multiple ones, the first one registered will be returned to the player when they eat the food item. If Bamboo Mod is installed, the first item will be the Bamboo Mod bamboo bowl.

```
mods.amt.BambooBasket.add(item);
```

Example:
```
mods.amt.BambooBasket.add(<minecraft:stick>);
```