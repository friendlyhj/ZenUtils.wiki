# ExpandVanillaFactory

ExpandVanillaFactory is a ZenExpansion of [VanillaFactory](https://docs.blamejared.com/1.12/en/Mods/ContentTweaker/Vanilla/Creatable_Content/VanillaFactory/).

## Creating Expand Contents

```zenscript
VanillaFactory.createEnergyItem(String unlocalizedName, int capacity, int maxReceive, int maxExtract);
VanillaFactory.createExpandBlock(String unlocalizedName, IBlockMaterialDefinition blockMaterial);
VanillaFactory.createExpandItem(String unlocalizedName);
VanillaFactory.createActualTileEntity(int id);
```

They return a new EnergyItem, ExpandBlock, ExpandItem, TileEntity instance.
