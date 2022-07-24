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
        .run(function(world) {
            print("the start of catenation");
        })
        // then, sleeps for 200 ticks
        .sleep(200)
        // then, after 200 ticks, sends a message to the player
        // 'then' method is equivalent to 'run' method, but it could be easier to read
        .then(function(world) {
            player.sendMessage("The message is shown 10 seconds after the player logs in");
        })
        // sleeps until the world is raining
        .sleepUntil(function(world) {
            return world.raining;
        })
        .then(function(world) {
            player.sendMessage("It is raining!");
        })
        // stop the catenation if the player is dead, to prevent potential memory leak
        // if a catenation is stopped, subsequent tasks will not be ran.
        .stopWhen(function(world) {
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

### Functions

Package: `mods.zenutils.IWorldFunction`

a function with an [IWorld](https://docs.blamejared.com/1.12/en/Vanilla/World/IWorld) parameter and no return value.

Package: `mods.zenutils.IWorldCondition`

a function with an [IWorld](https://docs.blamejared.com/1.12/en/Vanilla/World/IWorld) parameter and a boolean return value.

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
