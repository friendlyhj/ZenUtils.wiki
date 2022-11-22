# ZenUtilsPlayer

ZenUtilsPlayer is an expansion of [IPlayer](https://docs.blamejared.com/1.12/en/Vanilla/Players/IPlayer/) (`crafttweaker.player.IPlayer`).

## Calling the methods

As this is a ZenExpansion, you can simply call the methods on any IPlayer object, or any of it's subtypes.

## ZenMethods

```zenscript
// Replace item at the given index within player's inventory
// will return a bool that states if the replacement is successful
// playerObj.replaceItemInInventory(int inventorySlot, IItemStack itemStack);
playerObj.replaceItemInInventory(20, <item:minecraft:iron_ingot> * 4);

@since 1.12.3
// gets a statistic field of the player
// returns an int
// playerObj.readStat(PlayerStat stat);
playerObj.readStat(PlayerStat.getBasicStat("stat.jump"));
// adds a value to a statistic field
// the amount parameter can be omitted, default is 1
// playerObj.addStat(PlayerStat stat, int amount)
playerObj.addStat(PlayerStat.getBasicStat("stat.jump"), 4);
// sets a statistic field to zero
// playerObj.takeStat(PlayerStat stat)
playerObj.takeStat(PlayerStat.getBasicStat("stat.jump"));
```
