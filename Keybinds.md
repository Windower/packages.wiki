## Commands

### `/bind`
    /bind <keys> <command>

Creates a new keybind of <keys> with the given <command>.

> Each key in `<keys>` must be bridged with a `+`. `<command>` is one as normally written. Both allow for spacing and do not require quotation.

### `/unbind`
Deletes an existing keybind.

    /unbind <keys>

## Modifier Keys
These keys are no longer identified by the symbols used in v4.

##### Control Key:
> `ctrl` ; `control`
##### Alt Key:
> `alt`
##### Windows Key:
> `win` ; `windows`
##### Apps Key:
> `menu` ; `app` ; `apps` ; `application` ; `applications`

#### [Complete Key Map](Key-Map)
This page includes the neutral/english names for `<keys>` as well as the native keys of other supported languages.

## Example Usage
    /bind ctrl+alt+f1 /echo ding~
> Assigns the key combination `ctrl+alt+f1` to send the input `/echo ding~`

    /unbind ctrl+alt+f1
> Deletes the keybind combination `ctrl+alt+f1`.
