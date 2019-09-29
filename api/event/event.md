This library provides an implementation of an event mechanism. It allows registering functions to execute on certain events, and triggering those events, both within an addon and from a service to an addon and even between addons.

```lua
local event = require('event')
```

> ✔️ **Dependency Not Required**
>
> This library does not require an explicit dependency in the `manifest.xml` file for your package.

## Tables
The `event` table has the following entries:
* [event.new](#eventnew) : Create a new event.
* [[event.slim]] : An implementation of a lightweight and fast event mechanism.

---

<br/>

## event.new
Creates a new event object, which can then be used to trigger the event, and which can be sent to other instances so they can register functions to execute when triggered.

### Definition
```ts
function event.new() : event_object
```

### Parameters

### Return

**event_object** *[event_object](event_object)*

> The event object associated with the specified name. Can be used to register functions to specific commands.

<br/><br/>

## account.logout
This event is triggered when logging out of a FFXI character

### Definition
```ts
account.logout : event
```

### Event Parameters

This event does not receive any parameters.

<br/><br/>

## Data Entries

**account.logged_in** *boolean*
> `true` if logged in, `false` otherwise.

**account.name** *string*
> The name of the currently logged in character.

**account.id** *integer*
> The ID of the currently logged in character.

**account.server** *integer*
> The ID of the server currently logged in to.

**account.server_name** *string*
> The name of the server currently logged in to. `nil` if the server is unknown.
