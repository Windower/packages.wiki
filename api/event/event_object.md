```lua
local event = require('event')

local event_object = event.new()
```

Event objects are used as a mechanism to call previously registered functions at certain in-game or Windower specific events.

An event object contains the following functions:
* [event_object:register](#event_objectregister) <br/> Registers a function to execute on a certain event
* [event_object:unregister](#event_objectunregister) <br/> Removes a function from the event registry
* [event_object:trigger](#event_objecttrigger) <br/> Executes functions registered with the event object

---

<br/>

## event_object:register

Registers a function to execute for a certain event. The parameters to the specified function will be whatever [`trigger`](#event_objecttrigger) passes in.

### Definition

```ts
function event_object:register(fn : function)
```

### Parameters

**fn** *function*

> The function to execute. Should be able to receive whichever arguments are passed in by [`trigger`](#event_objecttrigger).

### Return

This function does not return any values.

<br/><br/>

## event_object:unregister

Removes a function from the event registry for this event. After this, it will no longer be called by [`trigger`](#event_objecttrigger).

### Definition

```ts
function event_object:unregister(fn : function)
```

### Parameters

**fn** *function*

> The function to remove from the registry.

### Return

This function does not return any values.

<br/><br/>

## event_object:trigger

Executes all functions registered to this event.

### Definition

```ts
function event_object:register(...args: any)
```

### Parameters

**...args** *any*

> Can be any type and number of arguments. Are passed to the registered functions in the same order. For *regular* events all caveats of serialization and deserialization apply. See the [serializer](serializer) documentation for more details.

### Return

This function does not return any values.
