# Reload Events

@since 1.7.2

ZenUtils allows you to reload events! ZenUtils uses its own script loader `reloadableevents` to reload events, but it doesn't load scripts when game initializes. So you need to use multiple script loaders. CraftTweaker loader to load events when game starts, ReloadableEvents loader to reload them.

## Using

Add `#loader crafttweaker reloadableevents` to your event scripts. Then execute `/ct reloadevents` to reload events.
