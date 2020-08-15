# ZenUtilsEntityItem

ZenUtilsPlayer is an expansion of [IPlayer](https://docs.blamejared.com/1.12/en/Vanilla/Players/IPlayer/) (`crafttweaker.player.IPlayer`).

## Calling the methods

As this is a ZenExpansion, you can simply call the methods on any IPlayer object, or any of it's subtypes.

## ZenMethods

```zenscript
// Replace item at the given index within player's inventory
// will return a bool that states if the replacement is successful
// playerObj.replaceItemInInventory(int inventorySlot, IItemStack itemStack);
playerObj.replaceItemInInventory(20, <item:minecraft:iron_ingot> * 4);
```
