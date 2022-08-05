# Catenation

@since 1.11.0

A catenation is a series of tasks that run each other after ticks. It replaces the old `DelayManager` with a clearer syntax and more features.

Catenation is not serialized. This means catenation is not persisted. All catenation will stop when the server stops, but it won't restart when the server restarts. You can use [custom world data](https://github.com/friendlyhj/ZenUtils/wiki/ZenUtilsWorld) to save some information during the catenation.

## Example

```zenscript

events.onPlayerLoggedIn(function(event as PlayerLoggedInEvent) {
    val player as IPlayer = event.player;
    if (event.player.world.remote) return;
    event.player.world.catenation() // builds a new catenation
        // first, prints a debug message to the log
        // the context is a data holder that catenation tasks share
        .run(function(world, context) {
            print("the start of catenation");
            context.data = world.time; // the data is an `IData`, int/long should be implicitly cast to IData
        })
        // then, sleeps for 200 ticks
        .sleep(200)
        // then, after 200 ticks, sends a message to the player
        // 'then' method is equivalent to 'run' method, but it could be easier to read
        .then(function(world, context) {
            player.sendMessage("The message is shown 10 seconds after the player logs in");
            player.sendMessage("You logged at world time" ~ context.data.asString());
        })
        // sleeps until the world is raining
        .sleepUntil(function(world, context) {
            return world.raining;
        })
        .then(function(world, context) {
            player.sendMessage("It is raining!");
        })
        // stop the catenation if the player is dead, to prevent potential memory leak
        // if a catenation is stopped, subsequent tasks will not be ran.
        .stopWhen(function(world, context) {
            return !player.alive;
        })
        // start the catenation
        .start();
});
```

The `start` method returns a catenation object. You can save it to a variable, and call `catenation.stop()` to stop the catenation manually. Although `stopWhen` method is suggested.

## Method List

### Catenation

the core object of the catenation system. Use `ICatenationBuilder` to build one.

Package: `mods.zenutils.Catenation`

`void stop()`

stops the catenation

`boolean isStopped()` or `stopped` getter

check if the catenation is stopped

### CatenationContext

The data holder that catenation tasks share.

Package: `mods.zenutils.CatenationContext`

CatenationContext contains an [IData](https://docs.blamejared.com/1.12/en/Vanilla/Data/IData) to save data between catenation tasks. Call `data` getter/setter or `getData`/`setData` methods to access it.

`void stop()`

stops the catenation

### IWorldFunction

Package: `mods.zenutils.IWorldFunction`

The IWorldFunction function is a function with the following parameters (in this order):

* [IWorld](https://docs.blamejared.com/1.12/en/Vanilla/World/IWorld) world: the world where catenation command is executed
* CatenationContext context: the data holder that catenation tasks share

The function doesn't have return value.

### IWorldCondition

Package: `mods.zenutils.IWorldCondition`

The IWorldFunction function is a function with the following parameters (in this order):

* [IWorld](https://docs.blamejared.com/1.12/en/Vanilla/World/IWorld) world: the world where catenation command is executed
* CatenationContext context: the data holder that catenation tasks share

The function should return a boolean.

### ICatenationBuilder

The builder of catenation. Use `world.catenation()` to create one.

Package: `mods.zenutils.ICatenationBuilder`

The return value is the builder itself to chain calling.

Runs the function immediately as a part of the catenation.

`ICatenationBuilder run(IWorldFunction function);`

Sleeps some ticks.

`ICatenationBuilder sleep(long ticks);`

Sleeps until the condition is met.

`ICatenationBuilder sleepUntil(IWorldCondition condition);`

Stops the catenation (subsequent tasks) if the condition is met.

`ICatenationBuilder stopWhen(IWorldCondition condition);`

Equivalent to `run` method.

`ICatenationBuilder then(IWorldFunction function)`

Builds and starts the catenation.

`Catenation start();`
