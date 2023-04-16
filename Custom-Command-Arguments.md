# Custom Command Arguments

Registering a custom argument is easy, just follow the following steps:

## Creating Custom Argument Class

Just make a class to represent the type of that argument
and make it extends `AbstractArgument`

Here's an example: 

```java
public final class ArgumentOfflinePlayer extends AbstractArgument<OfflinePlayer> {


	public ArgumentOfflinePlayer(@NotNull String id) {
		super(id, OfflinePlayer.class);
	}

	public ArgumentOfflinePlayer(@NotNull String id,
	                             boolean optional,
	                             boolean useRemainingSpace) {
		super(id, OfflinePlayer.class, optional, useRemainingSpace);
	}

	public ArgumentOfflinePlayer(@NotNull ArgumentData data) {
		super(data, OfflinePlayer.class);
	}
	
	@Override
	public OfflinePlayer parse(@NotNull Command<?> command, @NotNull String input) {
		return Bukkit.getOfflinePlayer(input);
	}


}
```
## Finally, Register the argument type
example:
```java
commandManager.typeRegistry().registerArgumentConverter(OfflinePlayer.class, ArgumentOfflinePlayer::new);
```
