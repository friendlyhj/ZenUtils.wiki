# ZenUtilsCommandSender

ZenUtilsCommandSender is ZenUtils' speacial [ICommandSender](https://docs.blamejared.com/1.12/en/Vanilla/Commands/ICommandSender/) object.
That means all of ICommandSender's methods are also available on this object!

## Importing the package

It might be required for you to import the package if you encounter any issues (like casting an Array), so better be safe than sorry and add the import.
`import mods.zenutils.command.ZenUtilsCommandSender;`

## Warning

Never instanceof or cast to ICommandSender's subclass! It will always return false or throw ClassCastException!
If you want to tranform it to player, you should call `CommandUtils::getCommandSenderAsPlayer`.
