If you'd like to embed General's systems into something else, you may want to pay attention to the spots in code listed below:

### `com.github.xemiru.general.CommandContext`

The context of commands should hold metadata about the execution of the command. If you have a user-based system where multiple users could call a command, you may want to add a sender property. You should probably also change the `sendMessage` and `sendError` methods.

Keep in mind that various messages from commands and errors may make use of the newline character.

At that point, the `sendMessage` and `sendError` methods residing in `CommandManager` may become obsolete. It's up to you whether or not they need to be kept.

### `com.github.xemiru.general.CommandManager`

Execution of commands may need to be different in some use cases. Refer to the private `processCommand` method in the command manager to see how you should try to reimplement command execution. The `handleCommand` and `completeCommand` methods, as well as `processCommand` itself may become obsolete after reimplementation.

Registration of commands might need to be different as well, in which case one should look to change the `addCommands` and `removeCommands` methods.

### `com.github.xemiru.general.stock.HelpExecutor`

The `HelpExecutor` is the default help command implementation. Even if you replace general command execution, the help command still remains for every parent command built using `ParentExecutor` (which the `Command.parent()` builder uses). You may want to change how the help text appears.