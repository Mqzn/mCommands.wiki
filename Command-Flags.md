# Command Flags
Flags are specific characters that start with '-' 
and can be used to modify the execution of the command syntax

## Creating and registering your own flags
```java
commandManager.flagRegistry().registerFlag(
				FlagInfo.builder("silent")
				.info(new Information("flag.silent", "Silently do things !"))
				.aliases("s", "sN")
				.build());
```