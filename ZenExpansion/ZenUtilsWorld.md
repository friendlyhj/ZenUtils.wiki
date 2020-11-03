# ZenUtilsWorld

ZenUtilsPlayer is an expansion of [IWorld](https://docs.blamejared.com/1.12/en/Vanilla/World/IWorld/) (`crafttweaker.player.IWorld`).

## Calling the methods

As this is a ZenExpansion, you can simply call the methods on any IWorld object, or any of it's subtypes.

## ZenMethods

Warning : If not find player, these methods will return **null**.

```zenscript
worldObj.getPlayerByName(String name); // return IPlayer
worldObj.getPlayerByUUID(CrTUUID uuid); // return IPlayer
worldObj.getAllPlayers(); // return List<IPlayer>
worldObj.getClosestPlayerToEntity(IEntity iEntity, double distance, boolean spectator); // return IPlayer
worldObj.getClosestPlayer(IWorld iWorld, double posX, double posY, double posZ, double distance, boolean spectator); // return IPlayer
worldObj.getEntities(); // return List<IEntity>
worldObj.getEntityItems(); // return List<IEntityItem>
```
