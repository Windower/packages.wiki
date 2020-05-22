This library facilitates sharing data between packages. Usually this refers to services and their respective libraries but can be just as well be used to communicate between different addons. The [server](shared.server) module is used to create and host the data.

```lua
local client = require('shared.client')
```

> ❗ **Dependency Required**
>
> To use this library, you must include `shared` in the `manifest.xml` file for your package:
> ```xml
> <dependency>shared</dependency>
> ```

## Tables
The `client` table has the following entries:
* [client.new](#clientnew) Returns a shared structure
* [client.configure](#clientconfigure) Configures the [ftype](ftype) to be fully usable

---

<br/>

## client.new

Returns a new structure previously created in another addon or service.

### Definition

```ts
function client.new(package_name : string, data_name : string) : struct
```

### Parameters

**package_name** *string*

> The name of the package where the shared object was created in.

**data_name** *string*

> The name of the associated shared object. Can be (and is usually) omitted if the sharing package only uses one shared object. Needs to match the `data_name` specified in the [server](shared.server) library.

### Return

**struct** *[struct](struct)*

> The [struct](struct) as defined on the [server](shared.server) side.

<br/><br/>

## client.configure

Sets up a deserialized [ftype](ftype). Adds metatables to structs and arrays and creates the necessary typedefs. This is a very rarely used function and is not required when using [client.new](#clientnew).

It is never needed when defining a struct directly, only when it is serialized and deserialized, since that process loses some information.

### Definition

```ts
function client.configure(ftype : ftype)
```

### Parameters

**ftype** *[ftype](ftype)*

> The type description of the structure, defined via the [struct](struct) library. In this case it is usually transmitted from the [server](shared.server) to client vie the [shared](shared) library or through [events](event).

### Return

This function does not return any values.
