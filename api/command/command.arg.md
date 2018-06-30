This library handles argument descriptors for use inside Windower's [[command library|command]].

```lua
local command = require('command')

local arg = command.arg
```

The `arg` table has the following entries:
* [[command.arg.register|command.arg.register]] Registers a new argument
* [[command.arg.register_type|command.arg.register_type]] Registers a new argument type
* [[command.arg.parse|command.arg.parse]] Returns an [[argument descriptor|argument_object]] parsed from a string
