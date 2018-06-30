Creates a new [[argument object|API:-argument_object]], which can then be used when [[registering functions|API:-command_object.register]].

```lua
local command = require('command')

local argument_object = command.arg.parse(description)
```

### Parameters

#### `description`: string

The description of the argument. This is a string of the following format:
```
name:type(options)=default
```

The string is further enclosed in either `<>` to denote a required parameter or `[]` to denote an optional parameter. The `options` are not required and what they do depends on the `type`. The following types and options are available by default (more can be added dynamically with [[command.arg.register_type|API:-command.arg.register_type]]):
* `string(pattern)`: A string parameter which must match `pattern`.
* `text()`: Will treat all remaining arguments as one large text, concatenating the remaining arguments by a space.
* `number(min,max)`: Will parse the parameter to a number and check if it's between the `min` and `max` values.
* `integer(min,max)`: Same as `number(min,max)` but also checks that the number is an integral value.
* `one_of(...)`: Checks if the parameter is one of the provided values.

Some examples:
```lua
'<foo>' -- A required argument named `foo`
'<foo:number>' -- A required parameter named `foo` and of type `number`
'[foo:integer(200,500)]' -- An optional parameter named `foo` and of type `number`,
                         -- between 200 and 500
'<foo:string(%a+)>*' -- At least one required parameter named `foo`, needs to match
                     -- the given pattern `%a+`, i.e. needs to be an all-letter token
'[foo:one_of(a,b)=a]' -- An optional parameter named `foo`, either `'a'` or `'b'`,
                      -- defaults to `'a'` if not provided
```

### Return

#### `argument_object`: [[argument_object|API:-argument_object]]

The argument object parsed from the given description. Can be used when registering functions.