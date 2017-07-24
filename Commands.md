Commands are pieces of code that can be invoked by a chat message.

Base syntax:  
`<command_prefix><command_name> {args}`  
ex. `!ping test`

The `command_prefix` indicates that the message sent is a command.  
The prefix can be canged in the settings.

The `command_name` is the name of the command to be invoked.

`args` is an optional list of strings that are passed to the command function.

## Adding new commands
There are currently 2 ways of adding new commands to the bot:
 1. Add an entry in a command set and 
 2. Create a new command via command (TODO: reference command to create commmands)

An entry in a command set can have the following attributes:

Property name | Type | Required | Description
--- | --- | --- | ---
name | `string` or `string[]` | **Required** | The name or names of the command
callback | `string` | **Required** | The name of a predefined function
usage | `string` | Optional | A short description of how to use the command
help| `string` | Optional | A short description of how to use the command
data | `object` | Optional | An object the `this.data` points to. Intended to be used to store static data
permissions | `string[]` | Optional | A list of permissions required to execute this command; If a user has one of the listed permissions he is authorized to execute the command

### Example definition
This command respondes with a random picture of a tree to the caller

```javascript
[
...
    {
        "name": "tree",
        "callback": "respondeRandomFile",
        "data": {
            "pictures": ["URL_to_a_tree_picture", "another_URL", ...]
        },
        "usage": "tree",
        "help": "Return a random picture of a tree!"
    }
...
]
```

## Command sets

Command sets are simply an array of command definitions, they can be loaded from JSON data and converted into command objects via `parseCommands()` in `command.js`.