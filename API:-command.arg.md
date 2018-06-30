This library handles argument descriptors for use inside Windower's [[command library|API:-command]].

```lua
local command = require('command')

local arg = command.arg
```

The `arg` table has the following entries:
* [[command.arg.register|API:-command.arg.register]] Registers a new argument
* [[command.arg.register_type|API:-command.arg.register_type]] Registers a new argument type
* [[command.arg.parse|API:-command.arg.parse]] Returns an [[argument descriptor|API:-argument_object]] parsed from a string
