The `CommandManager` object is the main entrypoint for any command execution. It's pretty lightweight; all you need to really do is instantiate it, give it commands and then let it go. User input should be funneled through `handleCommand` (and `completeCommand` if you're also implementing parameter completion).

```java
CommandManager manager = new CommandManager();
manager.addCommands(myCommand, myOtherCommand);

String userInput = // ... ;
manager.handleCommand(userInput);
```

The `handleCommand` and `completeCommand` methods also have two overloads, adding the ability to use a context factory function and to supply your own set of commands. The context factory is important for custom environments who need to add extra data to context objects, as this allows you to either return your own context object or modify the one given to the factory.

```java
cm.handleCommand("help", ctx -> ctx
    .setCustom("user", "My username!")
    .setCustom("email", "notarealemail@goaway.hi")
    .setCustom("permission", 99));
```

## Pre-executors

The command manager allows you to set a pre-executor which runs right before a command's executor. The pre-executor receives the `CommandContext` object that the `CommandExecutor` will receive and allows extra checks to be made prior to the execution of a command. Should the pre-executor return a non-empty `Optional<String>`, it is assumed that the pre-executor does not want the command to be ran. The system will throw a `CommandException` with the message contained by the `Optional` if it is not being dry-ran, otherwise the command silently fails.

```java
cm.setPreExecutor(ctx -> {
    String user = ctx.getCustom("user");
    int permission = ctx.getCustom("permission");
    if(permission < 99) return Optional.of("Missing permissions.");
    return Optional.empty();
});
```

## Output redirection

Command output goes through the `CommandManager` object's `sendMessage` and `sendErrorMessage` methods. These default to simply printing out to the standard output and error streams, though should you need this behavior changed, you can set the message handlers using `setMessageHandler` and `setErrorMessageHandler`.

```java
manager.setMessageHandler(message -> {
    // Prepend "Commands: " to each message from commands!
    System.out.println("Commands: " + message);
});
```