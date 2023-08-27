# Script Reloading

@since 1.12.0

ZenUtils allows you to reload some scripts. ZenUtils uses its own script loader `reloadable` to reload events, but it doesn't load scripts when game initializes. So you need to use multiple script loaders. CraftTweaker loader to load events when game starts, Reloadable loader to reload them.

These operations are reloadable:

* [Events](https://docs.blamejared.com/1.12/en/Vanilla/Events/Events)
* [LateSetCoTFunction](https://github.com/friendlyhj/ZenUtils/wiki/LateSetCoTFunction)
* [CustomCommand](https://github.com/friendlyhj/ZenUtils/wiki/ZenCommand)
* [Entity Drops](https://docs.blamejared.com/1.12/en/Vanilla/Entities/IEntityDefinition#drops)

## Using

Add `#loader crafttweaker reloadable` to your event scripts. Then execute `/ct reload` to reload them.

Or `#reloadable` for alias (since 1.14.0)
