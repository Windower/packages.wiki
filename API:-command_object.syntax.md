Generates a syntax description for the provided sub-command or all further nested sub-commands.

```lua
local command = require('command')

local command_object = command.new(name)

local syntax = command_object:syntax(...names)
```

### Parameters

#### `...names`: string

Sub-command names. If you want the syntax for the entire command tree then leave these parameters out:
```lua
local syntax = command_object:syntax()
```

If you want the syntax for a specific command only, like `abc` or `def` then do:
```lua
local syntax = command_object:syntax('abc')
local syntax = command_object:syntax('def')
```

### Return

#### `syntax`: string

The syntax description. This same string is printed in the help text for any command.