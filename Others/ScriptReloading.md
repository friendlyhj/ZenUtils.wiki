# Script Reloading

@since 1.12.0

ZenUtils allows you to reload some scripts. Run `/ct reload` command to reload scripts. By default, all scripts are not reloadable. Some configurations are required.

These operations are reloadable:

* [Events](https://docs.blamejared.com/1.12/en/Vanilla/Events/Events)
* [LateSetCoTFunction](https://github.com/friendlyhj/ZenUtils/wiki/LateSetCoTFunction)
* [CustomCommand](https://github.com/friendlyhj/ZenUtils/wiki/ZenCommand)
* [Entity Drops](https://docs.blamejared.com/1.12/en/Vanilla/Entities/IEntityDefinition#drops)

Install [ZenRecipeReload](https://curseforge.com/minecraft/mc-mods/zenrecipereload) to get recipe reloading.

## Using

Basically, Add `#reloadable` preprocessor to mark a script reloadable.

Or call `addReloadableLoader(loaderName as string)` global function to mark all scripts with a specific loader reloadable. For example: `addReloadableLoader("crafttweaker")`. But "reload" some unsupported operations may produce unexpected behaviors, you are supposed to add `#notreloadable` preprocessor to mark some script not reloadable explicitly.
