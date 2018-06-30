Registers a new argument type to use with [[command.arg.parse|API:-command.arg.parse]], and by extension when registering arguments or commands.

```lua
local command = require('command')

command.arg.register_type(name, arg_type)
```

### Parameters

#### `name`: string

The name under which to register this argument type.

#### `arg_type`: [[argument_type|API:-argument_type]]

A table containing the definitions for this type.

### Return

This function does not return any values.