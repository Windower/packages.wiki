This library allows addons to persist and load configuration options.

```lua
local settings = require('settings')
```

The `settings` table has the following entries:

- [settings.load](#settingsload) : Loads a set of configuration options from a file.
- [settings.save](#settingssave) : Saves a set of configuration options to a file.

---

## settings.load
Loads a table of configuration options from a file.

### Definition
```ts
function settings.load(defaults : table, path : string = 'settings.lua') : table
```

### Parameters

**defaults** *table*
> A table that contains the default configuration options.

**path** *string* [default: `'settings.lua'`]
> The path to the file that contains the configuration options.

### Return

**options** *table*
> A table that contains the loaded configuration options. The table returned is a combination of options loaded from the file, where available, and the defaults table, where not.

<br/><br/>

## settings.load
Saves a table of configuration settings to a file.

### Definition
```ts
function settings.save(options : table)
```

### Parameters

**options** *table*
> The table that contains the configuration options to save.

## settings.settings_change
An event that triggers on account login and account logout, when the configuration options are reparsed.

### Definition
```ts
settings.settings_change : event
```

### Parameters
This event does not receive any parameters.