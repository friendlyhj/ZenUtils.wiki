# EntityItemDeathEvent

@since 1.13.9

This event is fired when an entity item dies, because of lava, fire, void, etc, but not hopper and other transport devices.

## Event Class

`mods.zenutils.event.EntityItemDeathEvent`

## Event interface extensions

EntityItemDeath Event implements the following interfaces and are able to call all of their methods/getters/setters as well:

- [IEntityEvent](https://docs.blamejared.com/1.12/en/Vanilla/Events/Events/IEntityEvent)

## Event manager call

This code calls an event handler of EntityRemove event.

`events.onEntityItemDeath(function(event as EntityItemDeathEvent) {...} );`

## ZenGetters/ZenSetters

The following information can be retrieved/set during the event:

| ZenGetter       | Return Type                          |
|-----------------|--------------------------------------|
| `item`         | [IEntityItem](https://docs.blamejared.com/1.12/en/Vanilla/Entities/IEntityItem) |
| `damageSource`     | [IDamageSource](https://docs.blamejared.com/1.12/en/Vanilla/Damage/IDamageSource) |
