# Recipes

* Add a new for or remove a existing recipe from the tea maker
* Textures must be a full asset path (e.g. "defeatedcrow:textures/blocks/contents_kayaku.png")
* output: Resulting item, must be a stack of one.
* milk_output (optional): Resulting item after adding milk, must be a stack of one.
* input: Source item, must be a stack of one.
* texture: Texture for the contents without milk
* milk_texture (optional when milk_output is given): Texture for the contents with milk added.

```
mods.amt.TeaMaker.addRecipe(output, input, texture);
mods.amt.TeaMaker.addRecipe(output, milk_output, input, texture);
mods.amt.TeaMaker.addRecipe(output, milk_output, input, texture, milk_texture);
mods.amt.TeaMaker.removeRecipe(output);
```

Examples:
```
mods.amt.TeaMaker.addRecipe(<minecraft:stone>, <minecraft:stonebrick:3>, <minecraft:cobblestone>, "defeatedcrow:textures/blocks/contents_kayaku.png", "defeatedcrow:textures/blocks/contents_rice.png");
mods.amt.TeaMaker.removeRecipe(<DCsAppleMilk:defeatedcrow.filledCup:2>);
```
