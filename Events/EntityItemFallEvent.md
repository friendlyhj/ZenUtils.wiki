# EntityItemFallEvent

@since 1.13.8

This event is fired when an entity item falls down.

This event is not cancelled.

## Event Class

`mods.zenutils.event.EntityItemFallEvent`

## Event interface extensions

EntityItemFall Event implements the following interfaces and are able to call all of their methods/getters/setters as well:

- [IEntityEvent](https://docs.blamejared.com/1.12/en/Vanilla/Events/Events/IEntityEvent)

## Event manager call

This code calls an event handler of EntityRemove event.

`events.onEntityItemFall(function(event as EntityItemFallEvent) {...} );`

## ZenGetters/ZenSetters

The following information can be retrieved/set during the event:

| ZenGetter       | Return Type                          | Description |
|-----------------|--------------------------------------|---------------------|
| `item`         | [IEntityItem](https://docs.blamejared.com/1.12/en/Vanilla/Entities/IEntityItem) | The entity item |
| `distance`     | float | the distance to the entity item fall down |
| `blockStates`  | List\<[IBlockState](https://docs.blamejared.com/1.12/en/Vanilla/Blocks/IBlockState)> | Blocks that the entity item collided |
