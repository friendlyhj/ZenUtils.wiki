# GlobalFunctions

ZenUtils adds three global functions to zenscript.

* `typeof`: get an object's type. Returns String.
* `toString`: Returns a string representation of the object.
* `addRegexLogFilter`: takes a string regex, log messages that match the regex won't be log and sent to players. (totally suppressed)

## Example

```zenscript
print(typeof(<ore:ingotIron>));
print(toString(<ore:ingotIron>));
```

It will print:

```text
[INITIALIZATION][CLIENT][INFO] crafttweaker.mc1120.oredict.MCOreDictEntry
[INITIALIZATION][CLIENT][INFO] <ore:ingotIron>
```

## One more thing

These method can also be called in package `mods.zenutils.ZenUtils`. And due to internal limitation, the global function `typeof` cannot receive primitive classes (int, double, etc.) as the parameter. You can only use `typeof` method in the package to check the type of primitive classes.
