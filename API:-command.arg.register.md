Stores a [[argument object|API:-argument_object]], which can then be used when [[registering functions|API:-command_object.register]].

```lua
local command = require('command')

command.arg.register(name, argument)
```

### Parameters

#### `name`: string

The name under which to store the argument object.

#### `argument`: [[argument_object|API:-argument_object]] or string

This parameter is either an [[argument descriptor|API:-argument_object]] or a string which can be parsed by [[command.arg.parse|API:-command.arg.parse]]. In the latter case, that is exactly what will happen internally and it is meant as a convenience. The following are equivalent:
```lua
command.arg.register(name, arg_string)
command.arg.register(name, command.arg.parse(arg_string))
```

### Return

This function does not return any values.