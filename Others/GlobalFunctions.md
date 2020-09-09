# GlobalFunctions

ZenUtils add two global function to zenscript.

* `typeof`: get an object's type. Returns String.
* `toString`: Returns a string representation of the object.

## Example

```zenscript
print(typeof(<ore:ingotIron>));
print(toString((<ore:ingotIron>));
```

It will print:

```text
[INITIALIZATION][CLIENT][INFO] crafttweaker.mc1120.oredict.MCOreDictEntry
[INITIALIZATION][CLIENT][INFO] <ore:ingotIron>
```
