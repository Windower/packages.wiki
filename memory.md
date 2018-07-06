This library handles memory interactions (both reading and writing). Despite being a low level feature it is a high-level library which works off of [custom defined types](../blob/master/memory/types.lua). If you want a low level library to access memory you can use LuaJIT's native [`ffi` library](http://luajit.org/ext_ffi.html).

```lua
local memory = require('memory')
```

> ❗ **Dependency Required**
>
> To use this library, you must include `memory` in the `manifest.xml` file for your package:
> ```xml
> <dependency>memory</dependency>
> ```

## Tables
The `memory` table has an entry for each value defined in the `types.lua` file, and this can be adjusted dynamically. If you need a memory structure that is not defined in the files you can define it by simple assignment:
```lua
local structs = require('structs')

local struct = function(info, type)
    if type == nil then
        return structs.struct(info)
    end

    return structs.struct(type, info)
end

memory.some_new_structure = struct({'signature here'}, {
    field_a = {0x000, uint32},
    field_b = {0x028, float},
    field_c = {0x112, boolean},
})
```

The resulting structure can be used as you would any Lua table:
```lua
if memory.some_new_structure.field_c then
    print(('Type: %u, value: %f'):format(memory.some_new_structure.field_a, memory.some_new_structure.field_b))
end
```
