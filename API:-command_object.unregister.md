```lua
local command = require('command')

local command_object = command.new(name)

command_object:register(...names, fn, ...args)
```

### Parameters

#### `...names`: string

Sub-command names. If you want to unregister just the root `name` then leave these parameters out:
```lua
command_object:unregister()
```

If you want to unregister `/<name> abc ...` and `/<name> def ...` then do:
```lua
command_object:unregister('abc')
command_object:unregister('def')
```

### Return

This function does not return any values.