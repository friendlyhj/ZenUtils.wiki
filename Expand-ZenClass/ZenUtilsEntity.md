# ZenUtilsEntity

ZenUtilsEntity is an expansion of [IEntity](https://docs.blamejared.com/1.12/en/Vanilla/Entities/IEntity/) (`crafttweaker.entity.IEntity`).

## Calling the methods

As this is a ZenExpansion, you can simply call the methods on any IEntity object, or any of it's subtypes.

## ZenMethods

* void setMotionX(IEntity entity, double value)
* void setMotionY(IEntity entity, double value)
* void setMotionZ(IEntity entity, double value)
* void setMotionVector(IEntity entity, [IVector3d](https://docs.blamejared.com/1.12/en/Vanilla/World/IVector3d/) vector)
* UUID getUUID(IEntity entity)

```zenscript
// set entities` motion
// entityObj.setMotionX(double value);
// entityObj.setMotionY(double value);
// entityObj.setMotionZ(double value);
// entityObj.setMotionVector(IVector3d vector);
// They all return nothing.
entityObj.setMotionX(0.5);
entityObj.setMotionVector(crafttweaker.world.IVector3d.create(0.5D, 1.0D, 0.5D));

// get entities' unique ID
// will return CrTUUID object.
entityObj.getUUID();
```
