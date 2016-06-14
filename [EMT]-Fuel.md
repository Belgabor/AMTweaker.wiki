# Fuel (`v1.0`)

* Add fluids as fuel for the diesel generator
* fluid: The fluid to add. Amount is ignored.
* charge: The power equivalent the fluid provides. Use `/mt emt fuel` for reference

```
mods.emt.Fuel.add(fluid, charge);
mods.emt.Fuel.remove(fluid);
```

Example:
```
mods.emt.Fuel.add(<liquid:water>, 1);
mods.emt.Fuel.remove(<liquid:vodka_dc>);
```
