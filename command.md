This library handles command registration for use from within the FFXI chat log or the Windower console.

```lua
local command = require('command')
```

The `command` table has the following entries:
* [command.input](command.input) Inputs a command to the FFXI chat log
* [command.new](command.new) Creates a new base command
* [command.delete](command.delete) Deletes a previously created command
* [command.arg](command.arg) A collection of functions for treating command arguments
* [command.core](command.core) The low level command library
