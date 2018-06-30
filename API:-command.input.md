```lua
local command = require('command')

command.input(command, source)
```

### Parameters

#### `command`: `string`

The string to input.

#### `source`: `string` *default: `user`*

Indicates the source of the command. Possible values:
* `console`
* `client`
* `user`
* `macro`
* `sub_target`
* `sub_target_pc`
* `sub_target_npc`
* `sub_target_party`
* `sub_target_alliance`

### Return

This function does not return any values.