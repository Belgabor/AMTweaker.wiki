# Price (`v1.0`)

General note: Changing or removing prices is something _NOT_ directly supported by the API, so there may be subtle issues with it. So far it seems to work ok, so this is just warning. Especially manipulation shop prices is tricky, so it is currently only supported for shops I'm pretty sure it won't cause issues with.

It is **always** preferable to manipulate shop prices via a method provided by the mod implementing the shop if such is available.

The command can affect both shop prices and player prices (the price that shows up in the tooltip and is used for e.g. the SS2 shipping box or Showcaseaddon2 showcase).

* Add, change or remove MCE prices.
* item: The item to affect. For player prices it supports oredictionary, but see the caveats below. 
* price: The new MP price for the item. 
* shop: Name of the shop. Use `/mt mce shop` to list available ones.

Caveats: Prices set on ore dictionary tags are preserved as such and work alongside prices set for specific items, but have a _lower priority_. So if you want to change a price, always make sure first (with the `/mt mce price` commands) what the price is set for. Otherwise the change will not have the desired effect.

```
mods.mce.Price.set(item, price);
mods.mce.Price.remove(item);
mods.mce.Price.set(shop, item, price);
mods.mce.Price.remove(shop, item);
```

Example:
```
mods.mce.Price.set(<minecraft:glass>, 100);
mods.mce.Price.set(<ore:dustIron>, 121);
mods.mce.Price.remove(<minecraft:stick>);
mods.mce.Price.set("Cold Shop", <minecraft:stick>, 10);
mods.mce.Price.remove("Cold Shop", <minecraft:beef>);
```
