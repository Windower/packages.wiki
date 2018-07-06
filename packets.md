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
The `packets` table has the following entries:
* [packets:register](#packetsregister) Registers a function to execute on a matching packet
* [packets:unregister](#packetsunregister) Unregisters a function from the events on a matching packet
* [packets:new](#packetsnew) Creates a new matching packet
* [packets.last](#last-packet_object) Retrieves the last matching packet

"Matching packets" here mean any packet of the category this function is applied to, as this table can be accessed recursively to various deeper categories. For example:
```lua
packets
packets.incoming
packets.incoming[0x063]
packets.incoming[0x063][0x09]
```

All of these nested tables have the same entries. So you can do the following:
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

---

<br/>

## packets:register

Registers a function to execute for a packet of the category.

### Definition

```ts
function packets:register(fn : function)
```

### Parameters

**fn** *function*

> The function to execute. Will be called with the packet parsed according to the `types.lua` file as the argument.

### Return

This function does not return any values.

<br/><br/>

## packets:unregister

Unregisters a previously registered function for events of the given packet category.

### Definition

```ts
function packets:unregister(fn : function)
```

### Parameters

**fn** *function*

> The function to unregister. Must have been previously registered with [`packets:register(fn)`](#packetsregister).

### Return

This function does not return any values.

<br/><br/>

## packets:new

Creates a new packet object of the category.

### Definition

```ts
function packets:new(data : table = {}) : packet_object
```

### Parameters

**data** *table*

> A table with values to populate the packet with.

### Return

[*packet_object*](packet_object)

> The packet object, parsed according to the `types.lua` file.

<br/><br/>

## `packets` Data entries

#### **last** [*packet_object*](packet_object)

The last packet of the given category.
