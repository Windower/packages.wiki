Registers a function to execute for a certain command (or nested sub-commands). The parameters to the specified function will be arguments, as described by the argument descriptors.

```lua
local command = require('command')

local command_object = command.new(name)

command_object:register(...names, fn, ...args)
```

### Parameters

#### `...names`: string

Sub-command names. If you want to register just to the root `name` then leave these parameters out:
```lua
command_object:register(fn, ...args)
```

If you want to register `/<name> abc ...` and `/<name> def ...` then do:
```lua
command_object:register('abc', fn, ...args)
command_object:register('def', fn, ...args)
```

#### `fn`: function

The function to execute. Will be called with the parameters as specified by the following argument descriptors.

#### `...args`: [[argument_object|API:-argument_object]] or string

Each of the remaining arguments is either an [[argument descriptor|API:-argument_object]] or a string which can be parsed by [[command.arg.parse|API:-command.arg.parse]]. In the latter case, that is exactly what will happen internally and it is meant as a convenience. The following are equivalent:
```lua
command_object:register(fn, arg_string)
command_object:register(fn, command.arg.parse(arg_string))
```

### Return

This function does not return any values.