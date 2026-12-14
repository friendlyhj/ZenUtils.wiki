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

## Script Reloading Behavior (since 1.29.1)

ZenUtils uses generation-based class loading to isolate reloaded scripts and allow obsolete script classes to be garbage collected.

There are three kinds of scripts in terms of their lifecycle:

- **Permanent scripts (P):** Non-reloadable scripts loaded during game initialization.
- **Initial generation (G0):** Reloadable scripts loaded during game initialization.
- **Subsequent generations (G1, G2, ...):** Reloadable scripts loaded by each execution of `/ct reload`.

### Script References

During game initialization, permanent scripts and reloadable scripts share the same compilation environment and class loader. They can reference each other, as long as the referenced scripts have already been loaded.

Each subsequent reload creates a new generation with an independent class loader and compilation environment.

| Reference | Supported |
| --- | --- |
| P → P | Yes |
| P → G0 | Yes |
| G0 → P | Yes |
| G0 → G0 | Yes |
| Gn → P | Yes |
| Gn → Gn | Yes |
| Gn → G0 or previous generations | No, through normal script reference resolution |

Here, Gn represents any generation created by `/ct reload`.

References from permanent scripts to reloadable scripts are resolved during initialization. **They will continue to refer to the initial version (G0) of the reloadable scripts, rather than the latest generation.**

For example, if a permanent script calls a function defined in a reloadable script, modifying that function and running `/ct reload` will not change the behavior of the call from the permanent script.

### Global and Static Variables

Permanent scripts are not re-executed during script reloading. Their global and static variables retain their values.

Reloadable scripts, on the other hand, have their own global and static variables in each generation. These variables are initialized again whenever the scripts are reloaded.

Note that G0 and subsequent generations do not share their variables, even if they originate from the same script file.

For example, if a permanent script adds entries to a map defined in a reloadable script during initialization, those entries will remain in the G0 map. The newly initialized map in subsequent generations will not automatically contain those entries.

If some data is intended to be shared across reloads, it is recommended to define it in a permanent script.

### ZenClasses and Function Types

ZenClasses defined in permanent scripts retain their class identity across reloads.

ZenClasses defined in reloadable scripts are independent between generations. An instance of a ZenClass created in one generation cannot generally be used as an instance of the same ZenClass in another generation.

Function types whose signatures depend only on permanent ZenClasses, native Java types, or built-in types can be shared across generations.

This makes it possible to define a function variable in a permanent script and update its implementation from a reloadable script.

For example:

**bridge.zs**

```zenscript
static handler as function()void = function() {
    print("Default implementation");
};

function execute() as void {
    handler();
}
```

**implementation.zs**

```zenscript
#reloadable

scripts.bridge.handler = function() {
    print("Reloadable implementation");
};
```

Whenever `implementation.zs` is reloaded, it replaces the function stored in `bridge.zs`. Calling `scripts.bridge.execute()` will therefore use the latest implementation.

This pattern is recommended when permanent scripts need to execute reloadable logic, including logic called from mixin scripts.

Avoid exposing ZenClasses from reloadable scripts through permanent APIs that are intended to be used by subsequent generations.

### Event Handlers

Supported event handlers defined in permanent scripts remain registered across reloads.

Event handlers defined in reloadable scripts, including those from G0, are unregistered during script reloading. The new generation can then register its own event handlers.

Keeping G0 classes loaded does not mean that G0 event handlers remain registered.

### Class Loading and Memory Usage

The classes generated during initialization (P and G0) remain loaded for the lifetime of the game.

Each subsequent generation uses a new class loader. Classes from previous generations become eligible for garbage collection when they are no longer referenced.

However, keeping objects or functions from reloadable scripts in permanent variables or external Java objects may prevent their generations from being garbage collected. Make sure obsolete references are removed or replaced when reloading scripts.

### Known Limitations

- Reloading scripts does not automatically undo operations that do not support reloading.
- Script reloads do not migrate state between generations.
- Permanent scripts do not automatically redirect existing references to the latest generation of reloadable scripts.
- ZenScript expansions (`$expand`) are not yet fully isolated between generations.
- The `/ct reload` command is only supported in single-player (integrated server).

When designing scripts, it is recommended to keep shared data and shared ZenClass definitions in permanent scripts, while placing frequently modified logic in reloadable scripts.
