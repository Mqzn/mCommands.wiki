# Command Execution Coordination
You may define the type of coordination in the execution of all commands
by defining whether it's `SYNC` or `ASYNC`

You can easily do that by adding the type of coordination
as the 2nd parameter in your command manager constructor

## Synchronous Command Execution Coordinator
It's by default `SYNC`

## Asynchronous Command Execution Coordinator example:
```java
private SpigotCommandManager commandManager;

@Override
public void onEnable() {
   commandManager = new SpigotCommandManager(this, , CommandExecutionCoordinator.Type.ASYNC);
// now all commands will be executed asynchronously !
}
```
