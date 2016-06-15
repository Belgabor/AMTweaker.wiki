# Sandpit (`v1.0`)

Add or remove drops from the sand pit.

* item: dropped item
* weight: relative probability of the item getting dropped
* damage: optional, default 0. Fraction between 0 and 1. Item is maximally damages by this fraction of full durability (?, see below)
* enchanted: optional, default false. If true, item gets random enchants.

A note on damage: This property is not used in any vanilla drop and (to me) doesn't seem to work as intended. There's some calls to randomize damage, but in effect you always get an item exactly damaged to the fraction given. I recommend not using this and just setting the damage value via the item (see example)

```
mods.ss2.Sandpit.add(item, weight);
mods.ss2.Sandpit.add(item, weight, damage);
mods.ss2.Sandpit.add(item, weight, enchant);
mods.ss2.Sandpit.add(item, weight, damage, enchant);
mods.ss2.Sandpit.remove(item);
```

Example:
```
mods.ss2.Sandpit.add(<minecraft:gold_ingot>, 20);
mods.ss2.Sandpit.add(<minecraft:iron_shovel:200>, 1000, true);
mods.ss2.Sandpit.remove(<minecraft:stick>);

// This does not seem to work properly:
mods.ss2.Sandpit.add(<minecraft:iron_shovel>, 1000, 0.5, true);
```
