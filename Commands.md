# Commands
Commands are pieces of code that can be invoked by a chat message.

Base syntax:  
`<command_prefix><command_name> {args}`  
ex. `!ping test`

The `command_prefix` indicates that the message sent is a command: `!help`.  
The prefix can be canged in the settings.

The `command_name` is the name of the command to be invoked.

`args` is an **optional** list of strings that are passed to the command function.

## Adding new commands
To add new commands simply add an entry in the commands.js file.

An entry is an javascript object with the following properties:

Property name | Type | Description
--- | --- | ---
name | `string` or `string[]` | The name or names of the command
callback | `function(Message, string[])` | The function executed when the command is called; Message is a [discord.js Message](https://discord.js.org/#/docs/main/stable/class/Message "discord.js documentation") object
usage | `string` | A short description of how to use the command
context | `object` | The object the `this` keyword of the command function points to; It persists between function calls and should be used to store data.

> **NOTE:** The context object is the same between all guilds and DMs!