# Recipes (`v0.5`)

* Add a new or remove a existing brewing recipe for the barrel
* output: Resulting fluid.
* input: Source fluid.
* _Note_: Neither supports amounts, it is always one bucket to one bucket.
* _Note_: Removal is done by input fluid.

```
mods.amt.Barrel.addRecipe(output, input);
mods.amt.Barrel.removeRecipe(input);
```

Examples:
```
mods.amt.Barrel.addRecipe(<liquid:lava>, <liquid:water>);
mods.amt.Barrel.removeRecipe(<liquid:shothu_young>);
```
