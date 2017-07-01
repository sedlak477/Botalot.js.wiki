# Commands
Commands are pieces of code that can be invoked by a chat message.

Base syntax:  
`<command_prefix><command_name> {args}`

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
callback | `function(Message, string[])` | The function executed when the command is called