# Charge Items

* You can register items to provide battery charge for machines.
* item: The item to provide the charge, only supports a stack of one.
* charge: The amount of charge the item provides (for reference: citrus, disposable and advanced disposable battery are 800, 6400 and 12800 respectively)

```
mods.amt.Battery.registerChargeItem(item, charge);
mods.amt.Battery.unregisterChargeItem(item);
```

Example:
```
mods.amt.Battery.registerChargeItem(<minecraft:cake>, 20000);
mods.amt.Battery.unregisterChargeItem(<DCsAppleMilk:defeatedcrow.battery>);
```
