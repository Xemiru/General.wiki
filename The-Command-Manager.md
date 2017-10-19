The `CommandManager` object is the main entrypoint for any command execution. It's pretty lightweight; all you need to really do is instantiate it, give it commands and then let it go. User input should be funneled through `handleCommand` (or `completeCommand` if you're also implementing parameter completion).

```java
CommandManager manager = new CommandManager();
manager.addCommands(myCommand, myOtherCommand);

String userInput = // ... ;
manager.handleCommand(userInput);
```

Command output goes through the `CommandManager` object's `sendMessage` and `sendErrorMessage` methods. These default to simply printing out to the standard output and error streams, though should you need this behavior changed, you can set the message handlers using `setMessageHandler` and `setErrorMessageHandler`.

```java
manager.setMessageHandler(message -> {
    // Prepend "Commands: " to each message from commands!
    System.out.println("Commands: " + message);
});
```