A packet object is an object returned from the packet parser. It analyses incoming and outgoing packets and parses them according to the definition in the [`types.lua`](../blob/master/packet_service/types.lua) file. It merges that with technical packet data (id, direction, etc.).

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

Now the `fn` function might receive the following table as the argument:
```lua
{
    -- Technical data, always provided
    id = 23,
    direction = 'incoming',
    data = '...', -- binary string
    modified = false,
    injected = false,
    blocked = false,
    timestamp = 123456789,

    -- Content data, only provided based on what is defined in the types.lua
    chat = 1, -- /say
    gm = true, -- Sent by a GM
    zone = 48, -- Al Zahbi
    name = 'Dave', -- Name of the sender
    message = 'Jormy is looking forward to you...', -- Message
}
```