The file library adds functions for operating on files.

```lua
local file = require('file')
```

> ❗ **Dependency Required**
>
> To use this library, you must include `file` in the `manifest.xml` file for your package:
> ```xml
> <dependency>file</dependency>
> ```

## Tables
The `file` table has the following entries:
* [file.new](#filenew) : Create a new file object

---

<br/>

## file.new
Creates a new [file object](file_object), which can then be used to read from or write to it.

### Definition
```ts
function file.new(path) : file_object
```

### Parameters

**path** *string*

> The path to the file. Always prefer absolute paths, since relative paths will not be relative to the addon directory but to FFXI's current working directory, which is most likely the POL directory.

### Return

**file_object** *[file_object](file_object)*

> A [file object](file_object) for the provided path.
