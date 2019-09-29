This library facilitates dealing with packets.

```lua
local packets = require('packets')
```

> ❗ **Dependency Required**
>
> To use this library, you must include `packets` in the `manifest.xml` file for your package:
> ```xml
> <dependency>packets</dependency>
> ```

## Tables
The `packets` table can be nested to narrow down specific packets.
```lua
packets -- Represents all packets
packets.incoming -- Represents incoming packets
packets.outgoing -- Represents outgoing packets
packets.incoming[0x044] -- Represents packets with ID 0x044 (pet info)
packets.incoming[0x044][0x12] -- Represents packets with ID 0x044 for job 0x12 (pet info for PUP)
```

Each of those resulting tables provides the following entries:
* [packets:register](#packetsregister) Registers a function to execute on a matching packet
* [packets:unregister](#packetsunregister) Unregisters a function from the events on a matching packet
* [packets:register_init](#packetsregister) Registers a function to execute on a matching packet

"Matching packets" here mean any packet of the narrowed down category this function is applied to, depending on how far the table was nested:
```lua
 -- Will register a function to execute on every packet
packets:register(fn)
 -- Will register a function to execute on every incoming packet
packets.incoming:register(fn)
 -- Will register a function to execute on every incoming packet with ID 0x063
packets.incoming[0x063]:register(fn)
 -- Will register a function to execute on every incoming packet with ID 0x063 of type 0x09
packets.incoming[0x063][0x09]:register(fn)
```

In addition to that, if the nesting is deep enough to fully identify a packet, the following entries become available:
* [packets:inject](#packetsinject) Injects a new matching packet
* [packets:last](#packetslast) Retrieves the last matching packet

These will error since the nesting is not deep enough to fully identify a packet:
```lua
packets:inject(p)
packets.outgoing:inject(p)
-- There exist multiple types of this packet, so this is not nested deep enough
packets.outgoing[0x04E]:inject(p)
```

These will work, since they are enough to fully identify a packet:
```lua
packets.outgoing[0x04E][0x04]:inject(p)
-- Unlike 0x04E, 0x017 does not have multiple types, so this is nested deep enough
packets.incoming[0x017]:inject(p)
```

Whether or not a packet is nested deep enough depends on their definition in the [`types.lua`](../blob/master/packet_service/types.lua) file. For most packets the direction and ID is all that is required, but if a packet is defined with the `multiple` function it can be further specified by whatever name is given in the `key` field.

As an example, incoming packet 0x056 contains quest and mission information for a player. The structure in the file is defined as follows:
```lua
types.incoming[0x056] = multiple({
    base = struct({
        type            = {0x20, int16},
    }),
    key = 'type',
    lookups = {
        [0x0080] = --[[ ... ]],
        [0x00C0] = --[[ ... ]],
        --[[ ... ]]
    },
})
```

This means the different types of that packet share the same `int16` (number) that indicates their type, but can otherwise be structured differently. So to get the actual packet you need to provide the correct type. For completed ToAU quests and assaults this ID would be `0x00C0`, so if an addon wanted to get that data (and a proper library was not available to provide it) the code could look like this:
```lua
local check_assault = function(assault_id)
    local latest = packets.incoming[0x056][0x00C0]:last()
    if latest.completed_assaults[assault_id] then
        print('Assault completed!')
    else
        print('Assault missing.')
    end
end
```

---

<br/>

## packets:register

Registers a function to execute for a packet of the specified category.

### Definition

```ts
function packets:register(fn : function)
```

### Parameters

**fn** *function*

> The function to execute. Will be called with the [packet](packet_object) parsed according to the `types.lua` file as the first argument and [packet metadata](packet_info) as the second argument. Multiple functions can be registered for the same packet category, but one function cannot be registered multiple times. It will not error, but simply have no effect, the registered function will only be executed once, and only one [`unregister`](#packetsunregister) is required.

### Return

This function does not return any values.

<br/><br/>

## packets:unregister

Unregisters a function for packets of the specified category.

### Definition

```ts
function packets:unregister(fn : function)
```

### Parameters

**fn** *function*

> The function to unregister. Will have no effect if the function has not yet been registered or already unregistered before.

### Return

This function does not return any values.

<br/><br/>

## packets:register_init

Registers a table of functions to execute for packets of the specified categories. It also retrieves the last packet of each specified category and calls the respective function, in the order the packets were received in.

### Definition

```ts
function packets:register_init(fn_table)
```

### Parameters

**fn_table** *table*

> A mapping of packet IDs (and further specifiers) to functions. The functions are registered in the same way as individual registration via [`packets:register`](#packetsregister) and get passed the same arguments.
>
> As an example, if we wanted to register functions to execute on login and logout we could use the following:
> ```lua
> packets.incoming:register_init({
>     [{0x00A}] = function(p) -- 0x00A is sent on every zone in, needs further logic to disambiguate a fresh login
>         --[[ ... ]]
>     end,
>     [{0x00B, 0x01}] = function(p) -- 0x00B is sent on every zone out, but sub-type 0x01 is only used on full logout
>         --[[ ... ]]
>     end,
> })
> ```
>
> This code is roughly equivalent to this:
> ```lua
> packets.incoming[0x00A]:register(--[[ ... ]])
> packets.incoming[0x00B][0x01]:register(--[[ ... ]])
> ```
>
> The difference is that this way would not invoke the given functions on the last received packets, in the received order.

### Return

This function does not return any values.

<br/><br/>

## packets:inject

Injects a packet object of the specified category.

### Definition

```ts
function packets:inject(data : table)
```

### Parameters

**data** *table*

> A table with values to populate the packet with.

### Return

This function does not return any values.

<br/><br/>

## packets:last

Retrieves the last packet object and its metadata of the category.

### Definition

```ts
function packets:last() : packet_object, packet_info
```

### Parameters

This function does not take any parameters.

### Return

**packet** [*packet_object*](packet_object)

> The packet object, parsed according to the `types.lua` file.

**info** [*packet_info*](packet_info)

> The packet metadata.
