# Commands
Commands are pieces of code that can be invoked by a chat message.

Base syntax:  
`<command_prefix><command_name> {args}`  
ex. `!ping test`

The `command_prefix` indicates that the message sent is a command.  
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
> So if you have to save data per guild you have to adjust your code accordingly.

### Example definition
This command respondes with a random picture to the caller

```javascript
[
...
    {
        name: "tree",
        callback: function (message, args) {
            message.reply("Here is a lovely tree for you! :smile:", {
                // Select a random picture URL from the list
                files: [this.pictures[Math.floor(Math.random() * this.pictures.length)]]
            });
        },
        context: {
            pictures: ["https://upload.wikimedia.org/wikipedia/commons/thumb/e/eb/Ash_Tree_-_geograph.org.uk_-_590710.jpg/450px-Ash_Tree_-_geograph.org.uk_-_590710.jpg",
                "https://upload.wikimedia.org/wikipedia/commons/thumb/c/ca/Larix_decidua_Aletschwald.jpg/450px-Larix_decidua_Aletschwald.jpg",
                "https://upload.wikimedia.org/wikipedia/commons/thumb/2/2d/Dwarf_Japanese_Juniper%2C_1975-2007.jpg/456px-Dwarf_Japanese_Juniper%2C_1975-2007.jpg"]
        },
        usage: "!tree"
    }
...
]
```