# Recipes

* Add a new or remove a existing recipe for the clay pan
* output: Resulting item when using a Minecraft wooden bowl, only supports a stack of one.
* jbowl_output (optional): Resulting item when using a Bamboo Mod bamboo bowl, only supports a stack of one.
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
