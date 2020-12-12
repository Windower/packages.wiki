# Addon #

This addon provides a command to paste into the in-game chat from the clipboard. It does not provide key bindings by default.

----
## Commands ##

* 1: `/paste` - Paste the contents of your clipboard, if textual, to the in-game chat buffer at the current cursor's position.

----
## Notes ##

It does not provide key bindings by default, as some people may want different pasting behavior, or reserve typical bindings like `Ctrl`+`V` or `Shift`+`Insert` for other commands. So to bind it to e.g. `Ctrl`+`V` you would need to do it manually with `/bind ctrl+v /paste`.