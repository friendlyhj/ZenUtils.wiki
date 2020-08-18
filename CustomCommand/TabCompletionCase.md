# TabCompletionCase

TabCompletionCase Class allows you to add more tab completion cases.

## Importing the package

You'd better import the package to avoid errors and write script easier.

`import mods.zenutils.command.TabCompletionCase;`

## Adding a case

```zenscript
// TabCompletionCase.add(String key, List<String> values);
TabCompletionCase.add("test", ["abc", "def", "ghi"]);
```

## In actual compat

The example script needs [GameStage](https://www.curseforge.com/minecraft/mc-mods/game-stages) to run.

```zenscript
import mods.zenutils.command.ZenCommand;
import mods.zenutils.command.CommandUtils;
import mods.zenutils.command.TabCompletion;
import mods.zenutils.command.TabCompletionCase;

TabCompletionCase.add("stage", ["one", "two", "three", "four", "five", "six", "alpha", "beta"]);

val addGameStage as ZenCommand = ZenCommand.create("addstage");
addGameStage.getCommandUsage = function(sender) {
    return "commands.addstage.usage";
};
addGameStage.requiredPermissionLevel = 3;
addGameStage.tabCompletion = TabCompletion.create(["player", "stage"]);
addGameStage.execute = function(command, server, sender, args) {
    if (args.length == 2) {
        CommandUtils.getPlayer(server, sender, args[0]).addGameStage(args[1]);
    } else {
        CommandUtils.notifyWrongUsage(command, sender);
    }
}
addGameStage.register();
```
