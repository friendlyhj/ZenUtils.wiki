# EntityRemoveEvent

@since 1.12.2

EntityRemoveEvent is fired when an Entity destroyed or unloaded.

This event is not cancelled.

## Event Class

`mods.zenutils.event.EntityRemoveEvent`

## Event interface extensions

EntityRemove Event implements the following interfaces and are able to call all of their methods/getters/setters as well:

- [IEntityEvent](https://docs.blamejared.com/1.12/en/Vanilla/Events/Events/IEntityEvent)

## Event manager call

This code calls an event handler of EntityRemove event.

`events.onEntityRemove(function as EntityRemoveEvent {...} );`

## ZenGetters/ZenSetters

The following information can be retrieved/set during the event:

| ZenGetter       | Return Type                          |
|-----------------|--------------------------------------|
| `world`         | [IWorld](/Vanilla/World/IWorld/) |
