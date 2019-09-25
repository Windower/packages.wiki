## Commands

### `/bind`
Creates a new keybind with the given command.

    /bind [keys] [command]

### `/unbind`
Deletes an existing keybind.

    /unbind [keys]

## Key Assignment

##### `[keys]` The combined keys:
> Keys must be bridged with a `+`. Spaces are allowed and do not require quotation.

##### `[command]` The assigned command:
> Any command as it is normally written. Does not require quotation for lines containing spaces.

### Modifier Keys
These keys are no longer identified by the symbols used in v4.

##### Control Key:
> `ctrl` ; `control`
##### Alt Key:
> `alt`
##### Windows Key:
> `win` ; `windows`
##### Apps Key:
> `menu` ; `app` ; `apps` ; `application` ; `applications`

    As of 9/25/19 there is a bug preventing a bind with this key from registering.

### [Complete Key Map](Key-Map)
This page includes the neutral/english names for key as well as the native names and unique keys for the following languages; 日本語, Deutsche, Française, and Española.

## Example Usage
    /bind ctrl+alt+f1 /echo ding~
> Assigned key combo `ctrl+alt+f1` sends the input `/echo ding~`

    /unbind ctrl+alt+f1
> Deletes the keybind combination `ctrl+alt+f1`.
