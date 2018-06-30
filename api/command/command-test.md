This library handles command registration for use from within the FFXI chat log or the Windower console.

```lua
local command = require('command')
```

The `command` table has the following entries:
* [command.input](#commandinput) : Inputs a command to the FFXI chat log
* [command.new](#commandnew) : Creates a new base command
* [command.delete](#commanddelete) : Deletes a previously created command
* [command.arg](command.arg-test) : A collection of functions for treating command arguments
* [command.core](command.core) : The low level command library

---

## command.input
Inputs the given command to FFXI's internal command handler.

### Definition
```typescript
function command.input(command : string, source : command_source = 'user')
```

### Usage
```lua
local command = require('command')

command.input(command, source)
```

### Parameters

`command`: string

> The string to input.

`source`: [command_source](enums.command_source) *[default: `user`]*

> Indicates the source of the command.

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
Deletes a previously created command, removing all its registered sub-commands and their handlers.

```lua
local command = require('command')

command.delete(command_object)
```

### Parameters

#### `command_object`: [command_object](command_object)

The command object which was previously returned by [command.new](command.new).

### Return

This function does not return any values.