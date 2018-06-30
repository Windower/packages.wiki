This library handles command registration for use from within the FFXI chat log or the Windower console.

```lua
local command = require('command')
```

The `command` table has the following entries:
* [[command.input|API:-command.input]] Inputs a command to the FFXI chat log
* [[command.new|API:-command.new]] Creates a new base command
* [[command.delete|API:-command.delete]] Deletes a previously created command
* [[command.arg|API:-command.arg]] A collection of functions for treating command arguments
* [[command.core|API:-command.core]] The low level command library
