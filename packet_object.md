A packet object is a [*struct_object*](struct_object) returned from the packet parser. It analyses incoming and outgoing packets and parses them according to the definition in the [`types.lua`](../blob/master/packet_service/types.lua) file. The technical data of the packet (id, direction, etc.) not part of this. It is passed to a registered function as a second parameter.

## Example

Let's assume you register the following function:
```lua
local packets = require('packets')

packets.incoming[0x017]:register(fn)
```

The incoming packet `0x017` is defined as follows in the `types.lua` file:
```lua
-- Incoming Chat
types.incoming[0x017] = struct({
    chat                = {0x00, chat},
    gm                  = {0x01, bool},
    zone                = {0x02, zone},
    name                = {0x04, pc_name},
    message             = {0x14, string()}, -- Max of 150 characters
})
```

Now the `fn` function might receive the following [struct](struct_object) as the first parameter:
```lua
{
    -- Content data, only provided based on what is defined in the types.lua
    chat = 1, -- /say
    gm = true, -- Sent by a GM
    zone = 48, -- Al Zahbi
    name = 'Dave', -- Name of the sender
    message = 'Jormy is looking forward to you...', -- Message
}
```

And this [struct](struct_object) would be the second parameter:
```lua
{
    -- Technical data, always provided
    original = '...', -- binary string
    original_size = 256,
    modified = '...', -- binary string
    modified_size = 256,
    id = 23,
    direction = 'incoming',
    timestamp = 123456789,
    blocked = false,
    injected = false,
    path = '/incoming/23',
}
```