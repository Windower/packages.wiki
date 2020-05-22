The `ui.draw` table contains functions for drawing basic graphical primitives.

It contains the following entries:

- [ui.draw.rectangle](#uidrawrectangle) : Draws a simple rectangle with a specified location, size, and color.

---

## ui.draw.rectangle

### Definition
```ts
function ui.draw.rectangle(x : number, y : number, width : number, height : number, color : color_value)
```

### Parameters

**x** *number*
> The x-coordinate position for the top left corner of the rectangle.

**y** *number*
> The y-coordinate position for the top left corner of the rectangle.

**width** *number*
> The width of the rectangle.

**height** *number*
> The height of the rectangle.

**color** *[color_value](ui.color)*
> The color in which the rectangle should be drawn.

### Return

This function does not return any values.