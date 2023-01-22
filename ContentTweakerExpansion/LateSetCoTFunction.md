# LateSetCoTFunction

@since 1.8.0

ZenUtils allows you to set CoT function lately. It means you can set it in crafttweaker scripts. With [ScriptReloading](https://github.com/friendlyhj/ZenUtils/wiki/ScriptReloading), you even can reload it!

## Item Block Functions

ZenUtils adds CoT Item/Block bracket handler. You can get an [IItemRepresentation](https://docs.blamejared.com/1.12/en/Mods/ContentTweaker/Vanilla/Creatable_Content/Item/) or [IBlockRepresentation](https://docs.blamejared.com/1.12/en/Mods/ContentTweaker/Vanilla/Creatable_Content/Block/) by the expression below.

```zenscript
<cotItem:test_item>
<cotBlock:test_block>
```

Note: You still be required to register items and blocks in ContentTweaker scripts.

### Example

registerItems.zs

```zenscript
#loader contenttweaker
import mods.contenttweaker.VanillaFactory;

// register item foo
VanillaFactory.createItem("foo").register();
```

setFunction.zs

```zenscript
// the loader setting allows you to reload the script
#loader crafttweaker reloadable
import mods.contenttweaker.ActionResult;

// get the CoT item and set function
<cotItem:foo>.onItemUse = function(player, world, pos, hand, facing, blockHit) {
    player.sendMessage("burrrrrrrrr");
    return ActionResult.success();
}
```

## Tile Entity Functions

For ZenUtils Tile Entity Functions, You can call `VanillaFactory.putTileEntityTickFunction(int id, ITileEntityTick tileEntityTick)`. The function also is reloadable.
