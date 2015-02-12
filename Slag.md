# Loot

* Add items to the slag loot tables
* Remove items from the loot tables (`v0.2`). The any metadata/damage specifier is supported.
* Action is not undoable, so /mt reload will not remove a scripted heat source and you will get a warning about stuck edits
* item: The item to add
* tier: Rarity tier.
  * Tier 1: 55%
  * Tier 2: 30%
  * Tier 3: 10%
  * Tier 4: 4%
  * Tier 5: 1%
* tier is optional for removal.

```
mods.amt.Slag.addLoot(item, tier);
mods.amt.Slag.removeLoot(item);
mods.amt.Slag.removeLoot(item, tier);
```

Example:
```
mods.amt.Slag.addLoot(<minecraft:sandstone>, 1);
mods.amt.Slag.removeLoot(<minecraft:redstone>, 3);
mods.amt.Slag.removeLoot(<DCsAppleMilk:defeatedcrow.oreDust:*>);
```
