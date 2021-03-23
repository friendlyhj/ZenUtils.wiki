# DelayManager

@since 1.6.7

DelayManager allows you to run some code some ticks later.

## Package

`mods.zenutils.DelayManager`

## Add a delay work

```zenscript
// mods.zenutils.DelayManager.addDelayWork(DelayRunnable runnable, @Optional(valueLong = 1L) long delay);
import crafttweaker.event.PlayerLoggedInEvent;
import mods.zenutils.DelayManager;


events.onPlayerLoggedIn(function(event as PlayerLoggedInEvent) {
    if (event.player.world.remote) return;
    DelayManager.addDelayWork(function() {
        event.player.sendMessage("The message is shown 10 seconds after the player logs in");
    }, 10 * 20);
});
```

## Notes

The delay manager is relied the server, so you only can use it on server side. (use IWorld.remote to ensure it)

## DelayRunnable

It is a function with no arguments and return value, used to set delay code. Its package is `mods.zenutils.DelayRunnable`
