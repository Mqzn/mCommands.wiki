# Platform Manager

Each platform of the current main platforms (spigot/bungee)
has it's own command manager.

**CommandManager** has several implementations such as `SpigotCommandManager` and `BungeeCommandManager`
You could even make your own implementation if you are working on a custom platform .


## Command Manager
A command manager is responsible for registering commands and handling them
it can also be used to fetch the commands and adding other options to the lib

### Spigot Command Manager Example

```java
private SpigotCommandManager commandManager;

@Override
public void onEnable() {
   commandManager = new SpigotCommandManager(this);
}
```
