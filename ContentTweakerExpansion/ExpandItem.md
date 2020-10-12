# ExpandItem

ExpandItem adds some function that CoT forgets to support.

## Importing the package

`import mods.zenutils.cotx.Item;`

## ZenProperties

* IEntityItemUpdate onEntityItemUpdate (default null)
* boolean noRepair (default false)
* IGetEntityLifeSpan getEntityLifeSpan (default null)

## Expansion

EnergyItem extends [ItemRepresentation](https://docs.blamejared.com/1.12/en/Mods/ContentTweaker/Vanilla/Creatable_Content/Item/). That means all Methods and ZenProperties that are available for Items are also available for expand items!

## Linked Functions

### IEntityItemUpdate

Package name: `mods.zenutils.cotx.IEntityItemUpdate`

The function only has an [IEntityItem](https://docs.blamejared.com/1.12/en/Vanilla/Entities/IEntityItem/) parameter and need return a bool. Return true to skip any further update code.

### IGetEntityLifeSpan

Package name: `mods.zenutils.cotx.IGetEntityLifeSpan`

The function has IItemStack and [IWorld](https://docs.blamejared.com/1.12/en/Mods/ContentTweaker/Vanilla/Types/World/IWorld/) paremeters in order and need return int to retrieve ticks the dropped item can exist in world. The stardened value in 6000. (6000 ticks, 5 mins)
