This guide will describe how to read from and write to memory both with the core low level `ffi` and `scanner` libraries as well as with Windower's own `struct` and `memory` helper libraries. It assumes a basic understanding of native data layouts and data types.

In this guide the word "native" is used to represent any direct memory data that is not managed by the Lua runtime, whether created by the user or Windower or FFXI itself, as well as native functions that exist within FFXI.

One thing to keep in mind when working with memory is that crashes can be quite common, especially if you're unsure about what you're poking it. Lua's regular defense mechanisms do not catch these types of errors and FFXI is likely to crash if you dereference memory you are not supposed to access.

## FFI

LuaJIT provides an FFI library which is the core of all the memory interop. Its full documentation can be found [here](https://luajit.org/ext_ffi.html) and on subsequent pages and will not be elaborated much further, although some commonly used functions will be explained again.

For this guide, the important thing to know is that LuaJIT extends regular Lua by a new type called `cdata`. It is an opaque type meant to represent native data, such as a block of memory, a native struct or a pointer. The FFI library is the interface to handle `cdata` objects in Lua code. Within Lua, `cdata` is just like Lua's other data types (`string`, `boolean`, `number`, `table`, etc.) with the exception that every `cdata` object itself has its own native type, called the `ctype`. Those will also be elaborated upon.

### Create native objects

To create native objects there is one main mechanism in the FFI library, and it is `ffi.new`. It takes a C type and returns a `cdata` object of that type. Some examples:

```lua
local arr = ffi.new('int[10]')      -- Creates an array of ten integers

print(arr[3])                       -- Output: 0
arr[3] = 5
print(arr[3])                       -- Output: 5

local struct = ffi.new[[struct {
    int i;
    bool b;
    float f;
}]]                                 -- Creates a struct with the specified three members

print(struct.b)                     -- Output: false
struct.b = true
print(struct.b)                     -- Output: true

local ptr = ffi.new('int*')         -- Creates a new pointer object
                                    -- This is of very little use, since the pointer contents can be adjusted,
                                    -- but the pointer itself cannot, and LuaJIT zero-initialized all created
                                    -- values, which means 0 for numbers, false for booleans.
                                    -- So the result here is a null pointer, and dereferencing it will result
                                    -- in a FFXI crash

print(ptr[0])                       -- Crashes
```

Here `int`, `bool` and `float` are all known C types. For a full reference of available types consult the FFI docs linked above. You can create and name your own more complex structs based on those basic types using `ffi.cdef`:

```lua
ffi.cdef[[
    typedef struct {
        int i;
        bool b;
        float f;
    } sample_type;
]]

local struct = ffi.new('sample_type')
```

If you create a lot of objects this way, you can create a predefined `ctype` first, then pass that into `ffi.new`, instead of the string:

```lua
local array_type = ffi.typeof('char[0x10]')

local arr1 = ffi.new(array_type)
local arr2 = ffi.new(array_type)
local arr3 = ffi.new(array_type)
```

Since this is a common thing to do there is a shortcut for that, since every `ctype` is callable:

```lua
local array_type = ffi.typeof('char[0x10]')

local arr1 = array_type()
local arr2 = array_type()
local arr3 = array_type()
```

This increases performance, since it parses the C definition string only once.

### Work with existing memory

In addition to creating your own native objects you can also use these types to reference in-game data. As an example, let's consider the alliance structure. It is an array of 18 structures, one for each alliance member. The individual struct looks like this:

```lua
ffi.cdef[[
    typedef struct {
        void* alliance_info;
        char _unknown_04[2];
        char name[0x10];
        char _unknown_16[2];
        uint32_t id;
        uint16_t index;
        char _unknown_1E[6];
        uint32_t hp;
        uint32_t mp;
        uint32_t tp;
        uint8_t hp_percent;
        uint8_t mp_percent;
        uint16_t zone_id;
        uint16_t _duplicate_zone_id;
        char _unknown_36[2];
        uint32_t flags;
        char _unknown_3C[38];
        uint32_t _duplicate_id;
        uint8_t _duplicate_hp_percent;
        uint8_t _duplicate_mp_percent;
        bool active;
        char _unknown_7B[1];
    } alliance_member_type;
]]
```

Now the C runtime knows the name `alliance_member` and what struct it represents. To get an array of 18 such structs we would simply write:

```lua
ffi.cdef('typedef alliance_member_type alliance_type[18];')
```

Now we can use the name `alliance_type` to refer to the struct containing the data for the entire alliance, so we know what the alliance data *looks* like in memory. To work with it and manipulate it we need the location in memory, called the address. This is not often easy to get, but Windower provides a signature scanner in the `scanner` module. We will see how to use it later, for this example we will assume that we already have the address in a variable named `address`.

To use this we first need to convert the address we have to a `cdata` object that refers to that address, but looks like the `alliance_type` structure. We can get this simply by casting the address with the `ffi.cast` function. It takes a `ctype` as the first parameter and the object to cast as the second. In our example that would look like this:

```lua
local alliance = ffi.cast('alliance_type*', address)
```

Now the `alliance` variable contains a `cdata` object referring to the memory location provided in `address`, and usable in a manner similar to a table defined with the fields as declared in the `struct` definition above:

```lua
local me = alliance[0]          -- The first array member is always the current player
                                -- Note that, unlike Lua tables, cdata arrays go from 0 to n - 1.

print(me.hp_percent)
```

This will print out the current HP percentage of the first member in the alliance array, i.e. the currently logged in player. Similarly this value can be adjusted:

```lua
for i = 0, 17 do
    alliance[i].hp_percent = 100
end
```

This will make every alliance member display a full HP bar. Obviously it won't mean they will actually have full HP, but that is what the client will think. And unless this loop is applied every time the values change it will be overwritten once new packets come in.

### Limitations

The raw FFI library and the underlying mechanism in LuaJIT comes with some limitations, especially when coming from a Lua background, and certain things that Lua users take for granted are much harder to do in the native world, and `cdata` reflect those difficulties.

As an example, it is not possible to get the length of a `cdata` array. So once it is created you need to be aware of its length, or store it elsewhere to not overflow it. And if it does overflow, at best you will access garbage values, but possibly also overwrite other important values or even crash if you try to access invalid memory.

Another example that is particularly relevant to Lua users is that the strings you build with `char` arrays come with a number of limitations. For one, they are not strings and cannot be used that way. You always have to convert them from a char array (or pointer) with `ffi.string`. If we go by the above example, if we wanted to get an alliance member's name we can't just do `print(alliance[i].name)`, as it will only print out the `cdata` identifier. Instead we always have to do `print(ffi.string(alliance[i].name))`. This is made even more dangerous because `ffi.string` uses zero-termination as the indicator for string length, which FFXI does not always use. Alternatively we could pass the string length to the function, but since we cannot get the length of an array, as mentioned above, this also proves difficult.

To work around those limitations we provide the `struct` library, which is meant to be used when working with native data, especially when interfacing with FFXI data.

## `struct`

The `struct` lib was made specifically to work with native data and bridge the gap between Lua's convenience and C's low level mechanisms. Its full documentation can be found [here](struct), but this page will give a few examples of how to use it and how it can help avoid some of the pitfalls of the raw FFI mechanisms.
