The `command` table provides the following functions:

- [command.input](#command.input)
- [command.new](#command.new)
- [command.delete](#command.delete)

## command.input
Inputs the given command to FFXI's internal command handler.

```lua
local command = require('command')

command.input(command, source)
```

### Parameters

#### `command`: string

The string to input.

#### `source`: [command_source](enums.command_source) *[default: `user`]*

Indicates the source of the command.

### Return

This function does not return any values.

## command.new
Creates a new command object, which can then be used to register functions to execute based on given sub-commands.

```lua
local command = require('command')

local command_object = command.new(name)
```

### Parameters

#### `name`: string

The name of the command. Will be used as the command prefix when entering commands, e.g. when using `test` as the name, the command can be triggered by typing `/test ...` into the console or chat log.

### Return

#### `command_object`: [command_object](command_object)

The command object associated with the specified name. Can be used to register functions to specific commands.

Deletes a previously created command, removing all its registered sub-commands and their handlers.

```lua
local command = require('command')

command.delete(command_object)
```

## command.delete

### Parameters

#### `command_object`: [command_object](command_object)

The command object which was previously returned by [command.new](command.new).

### Return

This function does not return any values.