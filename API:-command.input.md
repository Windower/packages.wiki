Inputs the given command to FFXI's internal command handler.

```lua
local command = require('command')

command.input(command, source)
```

### Parameters

#### `command`: string

The string to input.

#### `source`: [[command_source|API Enums:-command_source]] *[default: `user`]*

Indicates the source of the command.

### Return

This function does not return any values.