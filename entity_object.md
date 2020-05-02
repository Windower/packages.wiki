```lua
local entities = require('entities')

local entity_object = entities[123]
```

The `entity_object` is returned by the [`entities`](entities) library primarily, as well as related libraries (like [`target`](target)). It is used to describes an in-game actor, which includes all PCs, NPCs, pets, trusts and monsters. The precise fields of this object are defined by the [`memory`](memory) package, in the [entity](../blob/master/memory/types.lua#L115-L215) section of the `types.lua` file.

