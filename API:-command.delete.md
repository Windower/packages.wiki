Deletes a previously created command, removing all its registered sub-commands and their handlers.

```lua
local command = require('command')

command.delete(command_object)
```

### Parameters

#### `command_object`: [[command_object|API:-command_object]]

The command object which was previously returned by [[command.new|API:-command.new]].

### Return

This function does not return any values.