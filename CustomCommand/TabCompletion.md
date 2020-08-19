# TabCompletion

TabCompletion Class is used to define ZenCommand's getTabCompletion.

## Importing the package

It might be required for you to import the package if you encounter any issues (like casting an Array), so better be safe than sorry and add the import.
`import mods.zenutils.command.TabCompletion;`

## Creating

You can use `create` static method to create such an instance.

```zenscript
// TabCompletion.create(String[] info);
TabCompletion.create(["player", "item"]);
```

## Members

The member of info will set the ZenCommand's tab completion. Different info member will get different tab completion list.

Below there is all members you can use. If you want more, see [TabCompletionCase](https://github.com/friendlyhj/ZenUtils/wiki/TabCompletionCase).

* empty: Empty List
* item: All items in the game
* block: All blocks in the game
* player: All online players in the server
* potion: All potions in the game
* x: the target position's X coordinate
* y: the target position's Y coordinate
* z: the target position's Z coordinate
