Commands are the main flesh of any command system, and General makes it relatively simple to make them. A builder for commands is provided in a static method of the `Command` class. Commands can have various properties to them each of which can be set through the builder. A quick description of each is listed below. **Bolded properties are required.**

|Property|Description|
|:--|:--|
|**name**|The name of the command. Extra names passed to this property are considered aliases, or alternate names that the command can be called with.|
|syntax|The static syntax of the command. If this is set, the system will use it instead of syntax generated from the Arguments object.|
|shortDescription|A short description of the command. Used by the help command when it needs to list all registered commands. If this isn't present, the help command will notify the user that it does not have short help text.|
|description|A full description of the command. Used by the help command when it is asked about this specific command. If this isn't present, the help command will use `shortDescription` instead.|
|**executor**|The executor holding the command's execution logic.|

>**Tip!**
>
>An alternate command builder can be received by instead calling the `parent()` method. The builder returned houses all the same properties with an additional `addCommand` method. The resulting command holds all other commands provided to it (including even more parent commands) and comes with a `help` subcommand.

### Example

```java
Command helloWorld = Command.builder()
    .name("hello")
    .shortDescription("Hello, world!")
    .description("Responds with \"Hello, world!\"")
    .executor((context, args, dry) -> {
        if(dry) return;
        context.sendMessage("Hello, world!");
    })
    .build();
```

# Executors

`CommandExecutor` objects hold the main execution logic for a command. It's a functional interface, meaning it's easy for you to define in code simply using a lambda. The parameters passed to its `execute` method have their own special features, and this section will go over each.

### The Command Context

The context of the command lets you know information about how the command was executed. This doesn't really contain too much; it's mostly meta information like what command was executed, the alias used to execute the command, etc. The context is also a command's main way to communicate with the person who sent the command, using its `sendMessage` method.

```java
(ctx, args, dry) -> {
    if(dry) return;
    ctx.sendMessage("Hello, user!");
};
```

Contexts may also have custom properties, retrievable from the `<T>getCustom(String)` method. These custom properties may be set by [a context factory in the call to the `CommandManager`.](https://github.com/Xemiru/General/wiki/The-Command-Manager) These properties should allow you to introduce more meta information like a user object, a permissions value, etc.

### The Arguments Object

The most special part of General is the Arguments object, as it is the core worker behind all of its special features -- namely, syntax generation and argument parsing.

[You might wanna read about argument parsers here, first.](https://github.com/Xemiru/General/wiki/Argument-Parsers)

Arguments are parsed using the `write` methods (alternatively the `named` methods if you want to change the typename). The write methods dictate the syntax of your command using the parsers you pass to it, and processes user input into the tokens you can use. You can retrieve the parsed parameters in the same order you declared them in using the `next` method.

```java
import static com.github.xemiru.general.ArgumentParsers.*;

// ...

(ctx, args, dry) -> {
    args.write(NUMBER)
        .write(INTEGER)
        .write(STRING);

    if(dry) return;
    double num = args.next();
    int intt = args.next();
    String str = args.next();
    // do stuff with these
};
```

>**Tip!**
>
>The `write`/`named` methods have useful overloads for verifying that a value is actually usable! You can pass a Predicate to these methods along with an error message should you need some extra checks on a parameter.
>
>```java
>args.named("amount", NUMBER, it -> it > 0, "amount must be at least one")
>```

Calling the `next` method will "lock in" the user's input. This doesn't necessarily mean anything -- you can still add more parameters after calling next and extend syntax even further. The next method is what causes any user errors to come to light, however. Should the user provide bad input, the `write` methods will hold the error until the next method is called. A `SyntaxException` will be thrown -- though in most cases, you won't need to care about it as the command manager who ran the command will catch it and notify the user of their error.

### The `dry` Parameter

Each example of a `CommandExecutor` so far always stopped execution of actual command logic when this `dry` parameter was true. This is because the `dry` parameter indicates that the execution is a dry-run; you aren't meant to actually cause any effects. A dry-run of a command happens when all the system wants is your syntax declaration and nothing more, to do things like reporting the correct usage of syntax to a user or to run command completions. Attempting to perform command logic during a dry run isn't the best idea, since you'd be running command logic when the user _hasn't requested it._ To further prevent bad things from happening, **the `Arguments` object will not allow you to call `next()` if it notices its context is being dry-run.**

In standard usage, a dry run happens..
* .. when tab completion is requested
* .. when something requests the command's syntax and it doesn't have a static syntax set

### Error handling

Should you feel something bad may happen during your command, it is up to you to throw a `CommandException`. The command system will recognize this as a foreseen failure, and pass the message within the exception onto the user. Alternatively, if the error happened because of bad user input that couldn't be caught by argument parsing, you can throw a `SyntaxException` to pass a message _and_ show the correct syntax of your command.

```java
(ctx, args, dry) -> {
    args.write(NUMBER);
    if(dry) return;

    double num = args.next();
    if(num == 0) throw new CommandException("Number can't be zero!");
    // ...
};
```

Any other exceptions that occur during the execution runtime of a command is considered a crash; the system will report it to the user accordingly.