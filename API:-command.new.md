Creates a new command object, which can then be used to register functions to execute based on given sub-commands.

```lua
local command = require('command')

local command_object = command.new(name)
```

### Parameters

#### `name`: string

The name of the command. Will be used as the command prefix when entering commands, e.g. when using `test` as the name, the command can be triggered by typing `/test ...` into the console or chat log.

### Return

#### `command_object`: [[command_object|API:-command_object]]

The command object associated with the specified name. Can be used to register functions to specific commands.