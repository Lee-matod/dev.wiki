There are a lot of functions and classes that are used within this extension to facilitate the execution of certain 
tasks. This page focuses on documenting the numerous features that are included in the dev extension, so you can 
implement them in your own code if you'd like to.

Note that not every function is documented and this is simply due to the too-specific of a scenario in which the 
function was made for.

## converters

These are custom converters that you can either add as a type hint to a command, or call within a script.

***

### `class` dev.converters.CodeblockConverter
A custom converter that identifies and separates normal string arguments from codeblocks.

Codeblock cleaning should be done later on as this does not automatically return the clean code.

Subclass of [discord.ext.commands.Converter](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html#discord.ext.commands.Converter).
> ### *await* convert(ctx, argument)
> The method that converts the argument passed in.
> #### Parameters
> - ctx([discord.ext.commands.Context](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html#discord.ext.commands.Context)) –
> The invocation context in which the argument is being using on.
> - argument([str](https://docs.python.org/3/library/stdtypes.html#str)) – The string that should get converted and 
> parsed.
>
> #### Returns
> Tuple[Optional[[str](https://docs.python.org/3/library/stdtypes.html#str)], Optional[[str](https://docs.python.org/3/library/stdtypes.html#str)]] – 
> A tuple with the arguments and codeblocks.

***

### `class` dev.converters.LiteralModes(modes, case_sensitive)
A custom converter that checks if a given argument falls under a [typing.Literal](https://docs.python.org/3/library/typing.html#typing.Literal) list.

Subclass of [discord.ext.commands.Converter](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html#discord.ext.commands.Converter).
#### Example Usage
```python
@bot.command()
async def foo(ctx: commands.Context, arg: LiteralModes[typing.Literal["bar", "ABC"], True]):
     ...

@bot.command()
async def bar(ctx: commands.Context, arg: LiteralModes[typing.Literal["foo"]]):
     ...
```
#### Parameters
- modes(Literal[[str](https://docs.python.org/3/library/stdtypes.html#str)]) – The list of strings that should be 
accepted.
- case_sensitive([bool](https://docs.python.org/3/library/functions.html#bool)) – Whether the modes are 
case-sensitive. Defaults to `False`.
> ### *await* convert(ctx, mode)
> The method that converts the argument passed in.
> #### Parameters
> - ctx([discord.ext.commands.Context](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html#discord.ext.commands.Context)) –
> The invocation context in which the argument is being using on.
> - mode([str](https://docs.python.org/3/library/stdtypes.html#str)) – The string that should get checked if it falls 
> under any of the specified modes.
> #### Returns
> Optional[[str](https://docs.python.org/3/library/stdtypes.html#str)] – The mode that was accepted, if it falls under 
> any of the specified modes.

***

### dev.converters.str_bool(content, default=None, *, additional_true=None, additional_false=None)
Similar to the [bool](https://docs.python.org/3/library/functions.html#bool) type hint in commands, this converts a 
string to a boolean with the added functionality of optionally appending new true/false statements.
#### Parameters
- content([str](https://docs.python.org/3/library/stdtypes.html#str)) – The string that should get converted to a
boolean.
- default(Optional[[bool](https://docs.python.org/3/library/functions.html#bool)]) – An optional boolean that gets 
returned instead of raising [discord.ext.commands.BadBoolArgument](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html#discord.ext.commands.BadBoolArgument) 
exception.
- additional_true(List[[str](https://docs.python.org/3/library/stdtypes.html#str)]) – A list of additional valid true 
answers.
- additional_false(List[[str](https://docs.python.org/3/library/stdtypes.html#str)]) – A list of additional valid false 
answers.
#### Returns
[bool](https://docs.python.org/3/library/functions.html#bool) – Whether the argument was considered `True` or `False` 
by the converter.
#### Raises
- [discord.ext.commands.BadBoolArgument](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html#discord.ext.commands.BadBoolArgument) 
– The argument that was passed could not be identified under any true or false statement.

***

### dev.converters.str_ints(content)
Converts a string to a list of integers.  
Integer separation is determined whenever a non-numeric character appears when iterating through the characters of
`content`.
#### Parameters
- content([str](https://docs.python.org/3/library/stdtypes.html#str)) – The string that should get converted to 
integers.
#### Returns
List[[int](https://docs.python.org/3/library/functions.html#int)] – A list of the integers found in the string.

***

### dev.utils.utils.clean_code(content)
Removes any leading and trailing back ticks from a string.
#### Parameters
- content([str](https://docs.python.org/3/library/stdtypes.html#str)) – The string that should be parsed.
#### Returns
[str](https://docs.python.org/3/library/stdtypes.html#str) – The cleaned up string without any leading or trailing 
backticks.

***

### dev.utils.utils.codeblock_wrapper(content, highlight_language="")
Add leading and trailing backticks to the given string.

You can optionally add a highlight language, as well as change the highlight language if `content` were to be 
wrapped in backticks.
#### See Also
https://highlightjs.org/
#### Parameters
- content([str](https://docs.python.org/3/library/stdtypes.html#str)) – The string that should get wrapped inside 
backticks.
- highlight_language([str](https://docs.python.org/3/library/stdtypes.html#str)) – The highlight language that should 
be used.
#### Returns
[str](https://docs.python.org/3/library/stdtypes.html#str) – The parsed codeblock.

***

### dev.utils.utils.escape(content)
A helper function that combines both [discord.utils.escape_markdown](https://discordpy.readthedocs.io/en/latest/api.html#discord.utils.escape_markdown) and [discord.utils.escape_mentions](https://discordpy.readthedocs.io/en/latest/api.html#discord.utils.escape_mentions)
#### Parameters
- content([str](https://docs.python.org/3/library/stdtypes.html#str)) – The string that should be escaped.
#### Returns
[str](https://docs.python.org/3/library/stdtypes.html#str) – The cleaned up string without any markdowns or mentions.

​
​
## discord interactions

These are all functions that directly interact in some way with Discord, either by sending or handling messages, or reacting.

***

### `class` dev.components.views.AuthoredView(author, *components)
A [discord.ui.View](https://discordpy.readthedocs.io/en/latest/interactions/api.html#discord.ui.View) wrapper that automatically adds an owner-only interaction check.
#### Parameters
- author(Union[types.User, [int](https://docs.python.org/3/library/functions.html#int)]) – The only user that is allowed to interact with this view.
- components([discord.ui.Item](https://discordpy.readthedocs.io/en/latest/interactions/api.html#discord.ui.Item)) – Components that will be automatically added to the view.
#### Attributes
- author([int](https://docs.python.org/3/library/functions.html#int)) – The ID of the user that was passed to the constructor of this class.

***
### `class` dev.components.views.ModalSender(modal, /, author, **kwargs)
A view that automatically creates a button that sends a modal.

Subclass of [AuthoredView](https://github.com/Lee-matod/dev/wiki/api#class-devcomponentsviewsauthoredviewauthor-components).
#### Parameters
- modal([discord.ui.Modal](https://discordpy.readthedocs.io/en/latest/interactions/api.html#discord.ui.Modal)) – The modal that will be sent on interaction.
- author(Union[types.User, [int](https://docs.python.org/3/library/functions.html#int)]) – The only user that is allowed to interact with this view.
- kwargs(Any) – Attributes that will be forwarded to the constructor of [discord.ui.Button](https://discordpy.readthedocs.io/en/latest/interactions/api.html#discord.ui.Button).
#### Attributes
- modal([discord.ui.Modal](https://discordpy.readthedocs.io/en/latest/interactions/api.html#discord.ui.Modal)) – The modal that was passed to the constructor of this class.
#### Methods
- sender([discord.ui.Button](https://discordpy.readthedocs.io/en/latest/interactions/api.html#discord.ui.Button)) – The button that handles sending the given modal.

***

### `class` *async with* dev.handlers.ExceptionHandler(message, /, on_error=None, *, save_traceback=False)
Handle any exceptions in an async context manager. 
If any exceptions are raised during the process' lifetime, the bot will try to add reactions depending on the exception value.

💢 – Syntax errors (EOFError, IndentationError).  
⏰ – Timeout errors (asyncio.TimeoutError, TimeoutError).  
❓ – Reference errors (ImportError, NameError).  
❗ – Runtime errors (IndexError, KeyError, TypeError, ValueError).  
⁉ – Arithmatic errors (ZeroDivisionError, FloatingPointError).  
‼ – Any other errors that don't fall under any of the previous categories.
#### Parameters
- message([discord.Message](https://discordpy.readthedocs.io/en/latest/api.html#discord.Message)) – The message that 
the reactions will be added to.
- on_error(Callable[[], Any]) – An optional, argument-less function that is called whenever an exception is raised 
inside the context manager. This function *can* be a coroutine.
- save_traceback([bool](https://docs.python.org/3/library/functions.html#bool)) – Whether to save a traceback if an 
exception is raised. Defaults to `False`.
> #### `classmethod` cleanup()
> Deletes any tracebacks that were saved if `send_traceback` was set to `True`.  
> This method should always get called once you have finished handling any tracebacks

***

### dev.handlers.replace_vars(string)
Replaces any instance of virtual variables with their respective values and returns the parsed string.
#### Parameters
- string([str](https://docs.python.org/3/library/stdtypes.html#str)) – The string that should get converted.
- scope([LocalGlobals](https://github.com/Lee-matod/dev/blob/main/docs/utils.md#class-devhandlersgloballocals__globalsnone-__localsnone-)) – The scope that will be used when dealing with variables.
#### Returns
[str](https://docs.python.org/3/library/stdtypes.html#str) – The converted string with the values of the virtual 
variables.

***

### `class` dev.pagination.Interface(paginator, author)
A paginator interface that implements basic pagination functionality.

Subclass of [discord.ui.View](https://discordpy.readthedocs.io/en/latest/api.html#discord.ui.View).
#### Parameters
- paginator([discord.ext.commands.Paginator](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html#discord.ext.commands.Paginator)) – A pagination instance from which to get the pages from.
- author(Union[types.User, [int](https://docs.python.org/3/library/functions.html#int)]) – The user that should be 
able to interact with this paginator. User ID or object can be passed.
#### Attributes
- paginator([discord.ext.commands.Paginator](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html#discord.ext.commands.Paginator)) – The pagination instance that was passed to the constructor.
- author([int](https://docs.python.org/3/library/functions.html#int)) – The ID of the user that is able to interact 
with this paginator. This is the result of the user ID or object that was passed to the constructor.
> #### `property` display_page
> [str](https://docs.python.org/3/library/stdtypes.html#str) – Returns the current page of the paginator.

> #### `property` current_page
> [int](https://docs.python.org/3/library/functions.html#int) – Returns the current page number of the paginator.

***

### `class` dev.pagination.Paginator
A [discord.ext.commands.Paginator](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html#discord.ext.commands.Paginator) 
wrapper.

This subclass deals with lines that are greater than the maximum page size by splitting them.

Subclass of [discord.ext.commands.Paginator](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html#discord.ext.commands.Paginator).
#### See Also
[discord.ext.commands.Paginator](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html#discord.ext.commands.Paginator)
> ### add_line(lines="", *, empty=False)
> A wrapper to the default [discord.ext.commands.Paginator.add_line](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html#discord.ext.commands.Paginator.add_line). 
> 
> Difference being that no TypeErrors are raised if the line exceeds the maximum page length.
> #### Parameters
> - line([str](https://docs.python.org/3/library/stdtypes.html#str)) – From [discord.ext.commands.Paginator.add_line](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html#discord.ext.commands.Paginator.add_line). 
> The line that should be added to the paginator.
> - empty([bool](https://docs.python.org/3/library/functions.html#bool)) – From [discord.ext.commands.Paginator.add_line](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html#discord.ext.commands.Paginator.add_line). 
> Whether an empty line should be added too.

***

### *await* dev.utils.functs.interaction_response(interaction, response_type, *args, **options)
Evaluates how to safely respond to a Discord interaction. 

`content`, `embed`, `embeds`, `file`, `files`, `modal` and `view` can all be optionally passed as 
positional arguments instead of keywords. Everything else that is available in 
[discord.InteractionResponse.send_message](https://discordpy.readthedocs.io/en/stable/interactions/api.html#discord.InteractionResponse.send_message)
and [discord.InteractionResponse.edit_message](https://discordpy.readthedocs.io/en/stable/interactions/api.html#discord.InteractionResponse.edit_message) 
remain as keyword arguments.

This replaces the token of the bot with '[token]' and converts any instances of a virtual variable's value back to
its respective key. 

If the response type is set to InteractionResponseType.MODAL, then the first argument passed to `args` 
should be the modal that should be sent.
#### See Also
[discord.InteractionResponse.send_message](https://discordpy.readthedocs.io/en/stable/interactions/api.html#discord.InteractionResponse.send_message), [discord.InteractionResponse.edit_message](https://discordpy.readthedocs.io/en/stable/interactions/api.html#discord.InteractionResponse.edit_message)
#### Parameters
- interaction([discord.Interaction](https://discordpy.readthedocs.io/en/stable/interactions/api.html#discord.Interaction)) – 
The interaction that should be responded to.
- response_type(types.ResponseType) – The type of response that will be used to respond to the interaction. 
[discord.InteractionResponse.defer](https://discordpy.readthedocs.io/en/stable/interactions/api.html#discord.InteractionResponse.defer) 
isn't included.
- args(Union[Sequence[Any], [discord.Embed](https://discordpy.readthedocs.io/en/latest/api.html#discord.Embed), [discord.File](https://discordpy.readthedocs.io/en/latest/api.html#discord.File), [discord.ui.View](https://discordpy.readthedocs.io/en/latest/api.html#discord.ui.View), [discord.ui.Modal](https://discordpy.readthedocs.io/en/latest/api.html#discord.ui.Modal), [str](https://docs.python.org/3/library/stdtypes.html#str)]) – 
Arguments that will be passed to [discord.InteractionResponse.send_message](https://discordpy.readthedocs.io/en/stable/interactions/api.html#discord.InteractionResponse.send_message) 
or [discord.InteractionResponse.edit_message](https://discordpy.readthedocs.io/en/stable/interactions/api.html#discord.InteractionResponse.edit_message). 
Embeds and files can be inside a list, tuple or set to send multiple of these types.
- options – Keyword arguments that will be passed to [discord.InteractionResponse.send_message](https://discordpy.readthedocs.io/en/stable/interactions/api.html#discord.InteractionResponse.send_message) 
or [discord.InteractionResponse.edit_message](https://discordpy.readthedocs.io/en/stable/interactions/api.html#discord.InteractionResponse.edit_message).
#### Returns
Optional[[Paginator](https://github.com/Lee-matod/dev/wiki/api#class-devpaginationpaginatorpaginator_type--prefix-suffix-max_size2000-linesepn)] – The paginator that is being used in the first message if `forced_paginator` was set to `False` and the function decided 
to enable pagination for the response.
#### Raises
- [ValueError](https://docs.python.org/3/library/exceptions.html#ValueError) – `response_type` was set to `MODAL`, but the first 
argument of `args` was not the modal.
- [TypeError](https://docs.python.org/3/library/exceptions.html#TypeError) – An invalid response type was passed.
- [IndexError](https://docs.python.org/3/library/exceptions.html#IndexError) – `content` exceeded the 2000-character limit, and 
`view` did not permit pagination to work due to the amount of components it included.

***

### *await* dev.utils.functs.send(ctx, *args, **options)
Evaluates how to safely send a Discord message.

`content`, `embed`, `embeds`, `file`, `files`, `stickers` and `view` are all positional arguments. Everything else that is 
available in [discord.ext.commands.Context.send](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html#discord.ext.commands.Context.send) 
remain as keyword arguments.

This replaces the token of the bot with '[token]' and converts any instances of a virtual variable's value back to its 
respective key.

#### See Also
[discord.ext.commands.Context.send](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html#discord.ext.commands.Context.send)
#### Parameters
- ctx([discord.ext.commands.Context](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html#discord.ext.commands.Context)) – 
The invocation context in which the command was invoked.
- args(types.MessageContent) – Arguments that will be passed to [discord.ext.commands.Context.send](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html#discord.ext.commands.Context.send). 
Embeds and files can be inside a list, tuple or set to send multiple of these types.
- options – Keyword arguments that will be passed to [discord.ext.commands.Context.send](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html#discord.ext.commands.Context.send)
as well as the option that specifies if the message is a codeblocks.
#### Returns
Tuple[[discord.Message](https://discordpy.readthedocs.io/en/latest/api.html#discord.Message), Optional[[Paginator](https://github.com/Lee-matod/dev/wiki/api#class-devpaginationpaginatorpaginator_type--prefix-suffix-max_size2000-linesepn)]] – The message that was sent and the paginator if `forced_pagination` was set to `False`.
#### Raises
- [IndexError](https://docs.python.org/3/library/exceptions.html#IndexError) – `content` exceeded the 2000-character limit, 
and `view` did not permit pagination to work due to the amount of components it included.

​
​
## interpreters

In addition to providing helper functions and classes, this extension also includes a public API of interpreters.
As of right now, the only interpreters that are available are Python and system shell evaluators.

***

### `class` *async for ... in* dev.interpreters.Execute(code, global_locals, args)
Evaluate and execute Python code.

If the last couple of lines are expressions, yields are automatically prepended.

#### Parameters
- code([str](https://docs.python.org/3/library/stdtypes.html#str)) – The code that should be evaluated and executed.
- global_locals([GlobalLocals](https://github.com/Lee-matod/dev/wiki/utils#class-devhandlersgloballocals__globalsnone-__localsnone-)) – The scope that will get updated once the given code has finished executing.
- args(Dict[[str](https://docs.python.org/3/library/stdtypes.html#str), Any]) – An additional mapping of values that will be forwarded to the scope of the evaluation.
#### Examples
```py
code = "for _ in range(3): print(i)"
#  Prints 'Hello World' 3 times
async for expr in Execute(code, GlobalLocals(), {"i": "Hello World"}):
    print(expr)

code = "1 + 1" \
       "2 + 2" \
       "3 + 3"
#  Yields the result of each statement
async for expr in Execute(code, GlobalLocals(), {}):
    print(expr)
```

***

### `class` *with* dev.interpreters.Process(session, cwd, cmd, /)
A class that wraps a [subprocess.Popen](https://docs.python.org/3/library/subprocess.html#subprocess.Popen) process

It is not recommended to instantiate this class. You should instead get an instance through [ShellSession.\_\_call\_\_](https://github.com/Lee-matod/dev/wiki/api#__call__script).
It is also recommended to use this class as a context manager to ensure proper process killing handling.

#### Parameters
- session([ShellSession](https://github.com/Lee-matod/dev/wiki/api#class-devinterpretersshellsession)) – The current session that this process will be bound to.
- cwd([str](https://docs.python.org/3/library/stdtypes.html#str)) – The current working directory that this process will be in.
- cmd([str](https://docs.python.org/3/library/stdtypes.html#str)) – The command that should get executed in a subprocess.

#### Attributes
- close_code(Optional[[int](https://docs.python.org/3/library/functions.html#int)]) – The exit code that the process obtains upon it being finished.
- cmd([str](https://docs.python.org/3/library/stdtypes.html#str)) – The command string that was passed to the constructor of this class.
- errput(List[[str](https://docs.python.org/3/library/stdtypes.html#str)]) – A list of exceptions that occurred during the lifetime of this process.  
This list is dynamically populated and exhausted, so it shouldn't be directly accessed.
- force_kill([bool](https://docs.python.org/3/library/functions.html#bool)) – Whether the process should be forcefully terminated.
- output(List[[str](https://docs.python.org/3/library/stdtypes.html#str)]) – A list of lines that have been outputted by the subprocess.  
This list is dynamically populated and exhausted, so it shouldn't be directly accessed.
- process([subprocess.Popen](https://docs.python.org/3/library/subprocess.html#subprocess.Popen)) – The actual subprocess.
> ### *await* run_until_complete(context=None, /, *, first=False)
> Continues executing the current subprocess until it has finished or is forcefully terminated.
> #### Parameters
> - context([discord.ext.commands.Context](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html#discord.ext.commands.Context)) – The invocation context in which the function should send the output to. If not given, it will return the output as a string when the subprocess is completed.
> - first([bool](https://docs.python.org/3/library/functions.html#bool)) – Whether this is the first command of the session. Defaults to `False`.
> #### Returns
> Union[Optional[Tuple[[discord.Message](https://discordpy.readthedocs.io/en/stable/api.html#discord.Message), Optional[[Paginator](https://github.com/Lee-matod/dev/wiki/api#class-devpaginationpaginator)]]], Optional[[str](https://docs.python.org/3/library/stdtypes.html#str)]] – If *context* was not `None`, then this returns the message and optional paginator that were sent, if any. Usually you shouldn't need these objects.  
> If instead *context* was `None`, then this returns the output of the subprocess when its lifetime is over.

> ### get_next_line()
> Tries to get the output of the subprocess within a 60-second time frame.
>
> You should let this function get called automatically by [run_until_complete](https://github.com/Lee-matod/dev/wiki/api#await-run_until_completecontextnone---firstfalse).
> #### Returns
> [str](https://docs.python.org/3/library/stdtypes.html#str) – The current lines that were outputted by the subprocess.
> #### Raises
> - [InterruptedError](https://docs.python.org/3/library/exceptions.html#InterruptedError) – The subprocess was forcefully killed.
> - [TimeoutError](https://docs.python.org/3/library/exceptions.html#TimeoutError) – The subprocess did not output anything in the last 60 seconds.

> ### `property` is_alive
> [bool](https://docs.python.org/3/library/functions.html#bool) – Whether the current process is active or has pending output to get formatted.

***

### `class` dev.interpreters.ShellSession
A system shell session.

To create a process, you must call an instance of this class with the command that you want to execute.
This will return a [Process](https://github.com/Lee-matod/dev/wiki/api#class-with-devinterpretersprocesssession-cwd-cmd-) object which you can use inside a context manager to handle the subprocess.  
It is recommended that you always use the process class inside a context manager so that it can be properly handled.
#### Attributes
- cwd([str](https://docs.python.org/3/library/stdtypes.html#str)) – The current working directory of this session. Defaults to the current working directory of the program.
#### Notes
Terminated sessions should not and cannot be reinitialized. If you try to reinitialize it, [ConnectionError](https://docs.python.org/3/library/exceptions.html?highlight=timeouterror#ConnectionError) will be raised.
#### Examples
```py
shell = ShellSession()
with shell("echo 'Hello World!'") as process:
    result = await process.run_until_complete()
print(result)  # Hello World!

with shell("pwd") as process:
    result = await process.run_until_complete()
print(result)  # If on a unix system, it will print your current working directory.

process = shell("cd Desktop")
with process:
    result = await process.run_until_complete()
print(result)  # Changes your current working directory to Desktop.

process = shell("pwd")
result = await process.run_until_complete()  # I do not recommend doing this!
print(result)  # If on a unix system, it will print Desktop as your current working directory.
```
> ### \_\_call\_\_(script)
> Creates a new subprocess and returns it.
>
> This is the equivalent of executing a command in the system's shell.
> #### Parameters
> - script([str](https://docs.python.org/3/library/stdtypes.html#str)) – The command that should be executed in the subprocess.
> #### Returns
> [Process](https://github.com/Lee-matod/dev/wiki/api#class-with-devinterpretersprocesssession-cwd-cmd-) – The process that wraps the executed command.
> #### Raises
> - [ConnectionRefusedError](https://docs.python.org/3/library/exceptions.html?highlight=timeouterror#ConnectionRefusedError) – The current session has already been terminated.

> ### format_process(p, /)
> Similar to [add_line](https://github.com/Lee-matod/dev/wiki/api#add_lineline), only that this should be called once.
> This method starts the session's interface, therefore it should only be called once the first command is executed.
> #### Parameters
> - p([Process](https://github.com/Lee-matod/dev/wiki/api#class-with-devinterpretersprocesssession-cwd-cmd-)) – The first process of the session.
> #### Returns
> [str](https://docs.python.org/3/library/stdtypes.html#str) – The full formatted message.

> ### add_line(line)
> Appends a new line to the current session's interface.
> #### Parameters
> - line([str](https://docs.python.org/3/library/stdtypes.html#str)) – The line that should get added to the interface.
> #### Returns
> [str](https://docs.python.org/3/library/stdtypes.html#str) – The full formatted message.

> ### set_exit_message(msg, /)
> This is a shorthand to [add_line](https://github.com/Lee-matod/dev/wiki/api#add_lineline) followed by setting [terminated](https://github.com/Lee-matod/dev/wiki/api#property-terminated) to `True`.
> #### Parameters
> - msg([str](https://docs.python.org/3/library/stdtypes.html#str)) – The last message that should get added to the interface of the current session.
> #### Returns
> [str](https://docs.python.org/3/library/stdtypes.html#str) – The full formatted message.

> ### `property` paginator
> Optional[[Paginator](https://github.com/Lee-matod/dev/wiki/api#class-devpaginationpaginator)] – The current paginator instance that is being used for this session, if any.

> ### `property` terminated
> [bool](https://docs.python.org/3/library/functions.html#bool) –  Whether this session has been terminated.

> ### `property` raw
> [str](https://docs.python.org/3/library/stdtypes.html#str) – The full formatted interface message of the current session.

> ### `property` suffix
> [str](https://docs.python.org/3/library/stdtypes.html#str) – Gets the current working directory command depending on the OS.

> ### `property` prefix
> Tuple[[str](https://docs.python.org/3/library/stdtypes.html#str)] – Gets the executable that will be used to process commands.

> ### `property` interface
> [str](https://docs.python.org/3/library/stdtypes.html#str) – The prefix in which each new command should start with in this session's interface.

> ### `property` highlight
> [str](https://docs.python.org/3/library/stdtypes.html#str) – The highlight language that should be used in the codeblock.