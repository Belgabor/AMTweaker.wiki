# Loot

* Add items to the slag loot tables
* item: The item to add
* tier: Rarity tier.
  * Tier 1: 55%
  * Tier 2: 30%
  * Tier 3: 10%
  * Tier 4: 4%
  * Tier 5: 1%


```
mods.amt.Slag.addLoot(item, tier);
```

Example:
```
mods.amt.Slag.addLoot(<minecraft:sandstone>, 1);
```
