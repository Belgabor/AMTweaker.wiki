# Large Furnace (`v1.0`)

The Large Furnace mostly supports all the commands available for vanilla crafting recipes. Removes do not support full recipes, only by output item.

Shaped recipes smaller than 3x3 should be supported properly.

```
mods.ss2.LargeFurnace.addShapeless(output, [input, ...]);
mods.ss2.LargeFurnace.addShaped(output, [[input, ...],...]);
mods.ss2.LargeFurnace.remove(item);
mods.ss2.LargeFurnace.removeShapeless(item);
mods.ss2.LargeFurnace.removeShaped(item);
```

Example:
```
mods.ss2.LargeFurnace.remove(<minecraft:slime_ball>);
mods.ss2.LargeFurnace.addShapeless(<minecraft:gold_ingot>, [<ore:ingotIron>, <minecraft:slime_ball>]);
mods.ss2.LargeFurnace.addShaped(<minecraft:gold_ingot>, [[<ore:ingotIron>, <minecraft:slime_ball>, <minecraft:slime_ball>],[<ore:ingotIron>, <minecraft:slime_ball>, <minecraft:slime_ball>]]);
```
