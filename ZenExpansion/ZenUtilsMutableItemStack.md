# ZenUtilsEMutableItemStack

ZenUtilsEntity is an expansion of [IMutableItemStack](https://docs.blamejared.com/1.12/en/Mods/ContentTweaker/Vanilla/Types/Item/IMutableItemStack/) (`mods.contenttweaker.MutableItemStack`).

As you can see, it needs to install [ContentTweaker](https://www.curseforge.com/minecraft/mc-mods/contenttweaker)

## Calling the methods

As this is a ZenExpansion, you can simply call the methods on any IMutableItemStack object, or any of it's subtypes.

## ZenMethods

```zenscript
// set items' tag
// mutableItemStackObj.setTag(IData data)
// IData must be DataMap, otherwise throw IleagalArgumentExpection!
mutableItemStackObj.setTag({Test : "test"});

// set items' tag to empty
mutableItemStackObj.setEmptyTag();
```

## In actual compat

```zenscript
import mods.contenttweaker.VanillaFactory;
import mods.contenttweaker.Item;
import crafttweaker.player.IPlayer;

val test as Item = VanillaFactory.createItem("test");
test.onItemUpdate = function(item, world, owner, slot, isSelected) {
    if (!world.remote && owner instanceof IPlayer) {
        val player as IPlayer = owner;
        item.setTag({WorldTime : world.time});
    }
};
test.register();
```
