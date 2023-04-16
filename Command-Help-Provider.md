# Command Help Provider

From it's name, it's a way to provide or define how the help topic of a command 
is displayed to the sender.

e.g: when you have alot of sub commands and want to add `/<command> help` 
this can be done automatically by adding a helper provider

## Implementing Help Provider
Create a class and simply implement the interface `CommandHelpProvider` 

Here's the example explaining other things you need to know
```java
public final class TestCommandHelpProvider implements CommandHelpProvider {

	/**
	 * The line style of the help topic
	 *
	 * @see Style
	 *
	 * @return how the line is displayed in the help topic
	 * e.g: "[style]========== Help Menu [style]============
	 * where style could be "&8&l&m"
	 */
	@Override
	public @NotNull Style lineStyle() {
		return Style.style(NamedTextColor.DARK_GRAY, TextDecoration.STRIKETHROUGH, TextDecoration.BOLD);
	}
	
	/**
	 * The header of the help topic
	 *
	 * @param label the command label (name)
	 * @return the header of the help topic
	 */
	@Override
	public @NotNull TextComponent header(String label) {
		return Component.text(label + "'s sub-commands");
	}


	/**
	 * The style of the syntax of a command
	 *
	 * @param syntax the syntax of a command
	 *
	 * @return The style of the syntax of a command
	 * @param <S> the sender type param
	 */
	@Override
	public @NotNull <S> Style syntaxStyle(@NotNull CommandSyntax<S> syntax) {
		return Style.style(NamedTextColor.YELLOW);
	}

}
```

## Registering your help provider

Simple and easy just like this:
```java
commandManager.setHelpProvider(new TestCommandHelpProvider());
```
