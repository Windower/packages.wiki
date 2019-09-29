```lua
local event = require('event')

local event_object = event.new()
local slim_event_object = event.slim.new()
```

Event objects are used as a mechanism to call previously registered functions at certain in-game or Windower specific events.

An event object contains the following functions:
* [event_object:register](#event_objectregister) <br/> Registers a function to execute on a certain event
* [event_object:unregister](#event_objectunregister) <br/> Removes a function from the event registry
* [event_object:trigger](#event_objecttrigger) <br/> Executes functions registered with the event object

## event vs event.slim

This object comes in two variants, the *regular* and the *slim* variant, accessed through [event](event) and [event.slim](event) respectively. They provide the same API and exhibit the same behavior, so this page will only describe the *regular* event. Their only difference is in their intended scope.

The *regular* event is made to be used between addons or services, i.e. different Lua states. This requires serializing and deserializing them, and they are made with that in mind and provide their own mechanisms for it. As a result this is also much slower. Due to their intended scope they also have the respective methods for triggering and registering events only on the respective side of serialization. When created they only have a [`trigger`](#event_objecttrigger) method. When serialized and deserialized they lose that method, but gain the [`register`](#event_objectregister) and [`unregister`](#event_objectunregister) methods.

The *slim* event is made specifically for in-addon events. Either inside the main addon directly, or, more commonly, between libraries and the addons requiring them. The advantage over *regular* events is that they are very fast and efficient. Triggering an event is just a function call. However, they cannot be used across addon or service boundaries.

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

> The function to execute. Should be able to receive whichever arguments are passed in by [`trigger`](#event_objecttrigger). Multiple functions can be registered for the same event, but one function cannot be registered multiple times. It will not error, but simply have no effect, the registered function will only be executed once, and only one [`unregister`](#event_objectunregister) is required.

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

> The function to remove from the registry. Will have no effect if the function has not yet been registered or already unregistered before.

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
