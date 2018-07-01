The user interface library renders widgets over the game window using an immediate-mode GUI.

```lua
local ui = require('ui')
```

The `ui` table has the following entries:

**[General Functions](#general-functions)**
- [ui.display](#uidisplay)
- [ui.window](#uiwindow)
- [ui.location](#uilocation)
- [ui.size](#uisize)
- [ui.space](#uispace)
- [ui.unindent](#uiunindent)
- [ui.indent](#uiindent)

**[Widget Functions](#widget-functions)**
- [ui.button](#uibutton)
- [ui.check](#uicheck)
- [ui.color_picker](#uicolor_picker)
- [ui.edit](#uiedit)
- [ui.image](#uiimage)
- [ui.progress](#uiprogress)
- [ui.radio](#uiradio)
- [ui.slider](#uislider)
- [ui.text](#uitext)

**[Tables](#tables)**
- [ui.color](ui.color)
- [ui.draw](ui.draw)
---

# General Functions

## ui.display

### Definition
```ts
// TypeScript formatted function definition
function libname.tablename.entry1(param1 : type1, param2 : type2 = 'default_value') : return_type
```

### Parameters

**param1** *type1*

> Description of parameter 1

**param2** *[type2](type2)* [default: `default_value`]

> Indicates the source of the command.
>
> ```lua
> -- Lua example if necessary
> ```

### Return

**entry1** *return_type*

> Description of whatever the function returns.

<br/><br/>

## ui.window
Renders a graphical window that contains other widgets and is configured with based on optional configuration parameters defined in the state table.

### Definition
```ts
function ui.window(id : string, state : window_state, fn : function) : window_state, boolean
```

### Parameters

**id** *string*
> Unique string identifier for the window.

**state** *[window_state](ui-window_state)*
> A table containing the configuration state of the window.

**fn** *function*
> The function that defines the UI widgets drawn within the window.
>
> **Note:** Widgets created inside a window are positioned relative to the extents of the window, not the entire game screen as with widgets created directly inside the [ui.display](#uidisplay) function.

<br/><br/>

## ui.location

<br/><br/>

## ui.size

<br/><br/>

## ui.space

<br/><br/>

## ui.unindent

<br/><br/>

## ui.indent

<br/><br/>

# Widget Functions

## ui.button
Description of the function that is the first table entry.

<br/><br/>

## ui.check

<br/><br/>

## ui.color_picker

<br/><br/>

## ui.edit

<br/><br/>

## ui.image

<br/><br/>

## ui.progress

<br/><br/>

## ui.radio

<br/><br/>

## ui.slider

<br/><br/>

## ui.text

<br/><br/>