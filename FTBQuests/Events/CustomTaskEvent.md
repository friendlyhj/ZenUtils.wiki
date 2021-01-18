# CustomTaskEvent

The event is used to define the checker and other logic of custom tasks.

## Importing the package

It might be required to import the class to avoid errors.

`import mods.zenutils.ftbq.CustomTaskEvent;`

## Extension

ChapterCompletedEvent extends IEventCancelable. That means all Methods and ZenGetters that are available for IEventCancelable are also available for ChapterCompletedEvent!

## ZenSetters and ZenGetters

| ZenGetter    | ZenSetter    | Type         | Description                                          |
|--------------|--------------|--------------|------------------------------------------------------|
| task         |              | Task         |                                                      |
|              | checker      | ITaskChecker |                                                      |
| checkTimer   | checkTimer   | int          | how many ticks is the checker function is called     |
| maxProgress  | maxProgress  | long         | Max progress of this task                            |
| enableButton | enableButton | bool         | Enable checking on button click                      |

## ITaskChecker

### Package

`mods.zenutils.ftbq.ITaskChecker`

### Usage

The function with the following parameters (in this order) will be called every tick.

* [IPlayer](https://docs.blamejared.com/1.12/en/Vanilla/Players/IPlayer/) player
* long currentProgress -> the current progress of the task

the function needs return a long representing the new progress of the task. If the new progress is equal to or bigger than maxProgress of task, the task is complete.
