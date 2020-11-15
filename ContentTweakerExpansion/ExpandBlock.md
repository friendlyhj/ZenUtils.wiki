# ExpandBlock

ExpandBlock adds some function that CoT forgets to support.

## Importing the package

`import mods.zenutils.cotx.Block;`

## ZenProperties

* IBlockActivated onBlockActivated (default null)
* IEntityWalk onEntityWalk (default null)
* IEntityCollided onEntityCollidedWithBlock (default null)
* [TileEntity](https://github.com/friendlyhj/ZenUtils/wiki/TileEntity) tileEntity (default null)

## Expansion

ExpandBlock extends [BlockRepresentation](https://docs.blamejared.com/1.12/en/Mods/ContentTweaker/Vanilla/Creatable_Content/Block/). That means all Methods and ZenProperties that are available for Blocks are also available for ExpandBlocks!

## Linked Functions

### IBlockActivated

Called when the block is right-clicked by a player.

Package name: `mods.zenutils.cotx.IBlockActivated`

It is a function with the following parameters (in this order):

* [IWorld](https://docs.blamejared.com/1.12/en/Mods/ContentTweaker/Vanilla/Types/World/IWorld/) world
* [IBlockPos](https://docs.blamejared.com/1.12/en/Mods/ContentTweaker/Vanilla/Types/Block/IBlockPos/) pos
* [ICTBlockState](https://docs.blamejared.com/1.12/en/Mods/ContentTweaker/Vanilla/Types/Block/ICTBlockState/) state
* [ICTPlayer](https://docs.blamejared.com/1.12/en/Mods/ContentTweaker/Vanilla/Types/Player/ICTPlayer/) player
* [Hand](https://docs.blamejared.com/1.12/en/Mods/ContentTweaker/Vanilla/Types/Player/Hand/) hand
* [Facing](https://docs.blamejared.com/1.12/en/Mods/ContentTweaker/Vanilla/Types/Block/Facing/) facing
* [Position3f](https://docs.blamejared.com/1.12/en/Vanilla/Utils/Position3f/) blockHit

The function needs to return a bool.

### IEntityWalk

Package name: `mods.zenutils.cotx.IEntityWalk`

It is a function with the following parameters (in this order):

* IWorld world
* IBlockPos pos
* IEntity entity

### IEntityCollided

Package name: `mods.zenutils.cotx.IEntityCollided`

It is a function with the following parameters (in this order):

* IWorld world
* IBlockPos pos
* ICTBlockState state
* IEntity entity
