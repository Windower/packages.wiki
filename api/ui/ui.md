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
- [ui.indent](#uiindent)
- [ui.unindent](#uiunindent)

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
Renders a graphical window that contains other widgets and is configured based on optional configuration parameters defined in the state table.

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
> **Note:** Widgets created inside a window are positioned relative to the extents of the window, rather than relative to the entire game screen as with widgets created directly inside the [ui.display](#uidisplay) function.

### Return
**state** *[window_state](ui-window_state)*
> A table containing the configuration state of the window.

**closed** *boolean*
> Specifies whether the window is closed.

<br/><br/>

## ui.location
Specifies the position of the next widget to be rendered.

> **Note:** For widgets inside [ui.display](#uidisplay), the position is relative to the full game window. For widgets inside a [UI window](#uiwindow), the position is relative to the extents of the window.

### Definition
```ts
function ui.location(x : number, y : number)
```

### Parameters

**x** *number*
> The x-coordinate position for the next widget.

**y** *number*
> The y-coordinate position for the next widget.

### Return
This function does not return any values.

<br/><br/>

## ui.size
Specifies the dimensions of the next widget to be rendered.

### Definition
```ts
function ui.location(width : number, height : number)
```

### Parameters

**width** *number*
> The width of the next widget, in pixels.

**height** *number*
> The height of the next widget, in pixels.

### Return
This function does not return any values.

<br/><br/>

## ui.space

### Definition
```ts
function ui.space()
```

### Parameters
This function has no parameters.

### Return
This function does not return any values.

<br/><br/>

## ui.indent

### Definition
```ts
function ui.indent()
```

### Parameters
This function has no parameters.

### Return
This function does not return any values.

<br/><br/>

## ui.unindent

### Definition
```ts
function ui.unindent()
```

### Parameters
This function has no parameters.

### Return
This function does not return any values.

<br/><br/>

# Widget Functions

## ui.button
Renders a clickable button widget.

### Definition
```ts
function ui.button(id : string, text : string, checked : boolean = false, enabled : boolean = true) : boolean
```

### Parameters

**id** *string*
> Unique identifier for the widget.

**text** *string*
> Text label to write on the button.

**checked** *boolean*
> Specifies whether the button is pressed; used to create a toggle button.

**enabled** *boolean*
> Specifies whether the button is enabled and can be clicked.

### Return

**pressed** *boolean*
> Returns the state of the button: **true** for pressed, **false** for not pressed.

<br/><br/>

## ui.check
Renders a three-state checkbox widget.

### Definition
```ts
function ui.check(id : string, checked : boolean = nil, enabled : boolean = true) : boolean
```

### Parameters

**id** *string*
> Unique identifier for the widget.

**checked** *boolean*
> Specifies the current state of the checkbox:
> - **true** : The box is checked.
> - **false** : The box is unchecked.
> - **nil** : The box is indeterminate.

**enabled** *boolean*
> Specifies whether the checkbox is enabled and can be toggled.

### Return

**checked** *boolean*
> The current state of the checkbox:
> - **true** : The box is checked.
> - **false** : The box is unchecked.
> - **nil** : The box is indeterminate.

<br/><br/>

## ui.color_picker
Renders a graphical color picker widget.

### Definition
```ts
function ui.color_picker(id : string, color : color_value, enabled : boolean = true) : color_value
```

### Parameters

**id** *string*
> Unique identifier for the widget.

**color** *[color_value](ui.color)*
> The integer value of the color currently selected in the color picker.

**enabled** *boolean*
> Specifies whether the color picker is enabled and can be manipulated.

### Return

**color** *[color_value](ui.color)*
> The integer value of the color currently selected in the color picker.

<br/><br/>

## ui.edit

### Definition
### Parameters
### Return
This function does not return any values.

<br/><br/>

## ui.image
Renders an image from a source file.

### Definition
```ts
function ui.image(path : string, color : color_value = 'white')
```

### Parameters

**path** *string*
> The absolute path to the source image file.

**color** *[color_value](ui.color)*
> The color to overlay on the rendered image.

### Return
This function does not return any values.

<br/><br/>

## ui.progress
Renders a progress bar widget.

### Definition
```ts
function ui.progress(value : number, color : color_value = 'accent')
```

### Parameters
**value** *number*
> Fractional number representing the percentage of the progress bar that is filled.

**color** *[color_value](ui.color)*
> The color used to fill the progress bar.

### Return
This function does not return any values.

<br/><br/>

## ui.radio

### Definition
### Parameters
### Return
This function does not return any values.

<br/><br/>

## ui.slider

### Definition
### Parameters
### Return
This function does not return any values.

<br/><br/>

## ui.text
Renders a widget containing [optionally-formatted](ui-text-formatting) text.

### Definition
```ts
function ui.text(text : string, color : color_value = 'white')
```

### Parameters

**text** *string*
> The string of text to render in the widget. The string may include basic Markdown formatting and [formatting strings](ui-text-formatting).

### Return
This function does not return any values.