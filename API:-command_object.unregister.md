Unregisters a previously registered function by the given sub-command, if any. If omitted, the root command will be unregistered, but this will not remove the core handler. To completely remove a command, call [[command.delete(command_object)|API:-command.delete]].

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