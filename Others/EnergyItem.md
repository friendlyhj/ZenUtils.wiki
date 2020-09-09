# EnergyItem

ZenUtils allow ContentTweaker to add item with RF!

## Importing the package

You'd better import the package to avoid errors and write script easier.

`import mods.zenutils.EnergyItem;`

## Creating an instance

You can simply use VanillaFactory.

`VanillaFactory.createEnergyItem(String unlocalizedName, int capacity, int maxReceive, int maxExtract)`

## Expansion

EnergyItem extends [ItemRepresentation](https://docs.blamejared.com/1.12/en/Mods/ContentTweaker/Vanilla/Creatable_Content/Item/). That means all Methods and ZenProperties that are available for Items are also available for energy items!

## ZenProperties

It doesn't have special ZenProperties own.
