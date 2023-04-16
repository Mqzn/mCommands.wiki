# Command Captions
To create a caption => firstly, we need to understand what is a caption

A caption is a message output to the command sender, each caption has it's own unique key identifying it

## Creating Command Captions

**First step**: create the caption key
example: 
```java
@NotNull
private final static CaptionKey SOME_ERROR_CAPTION = CaptionKey.of("execution.error");
```

**Second step**: Create the caption it's self
example:
```java
Caption<CommandSender> errorCaption = Caption.<CommandSender>builder(SOME_ERROR_CAPTION)
						.withMessage((sender, context, ex) -> Component.text("Some error, ugh idk !", NamedTextColor.RED)).build();
```

**Third step**: registering the caption in the command manager
example:
```java
commandManager.captionRegistry().registerCaption(errorCaption);
```
