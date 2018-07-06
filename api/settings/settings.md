This library allows addons to persist and load configuration options.

```lua
local settings = require('settings')
```

> ❗ **Dependency Required**
>
> To use this library, you must include `settings` in the `manifest.xml` file for your package:
> ```xml
> <dependency>settings</dependency>
> ```

## Tables
The `settings` table has the following entries:

- [settings.load](#settingsload) : Loads a set of configuration options from a file.
- [settings.save](#settingssave) : Saves a set of configuration options to a file.
- [settings.settings_change](#settingssettings_change) : Event that triggers when the configuration options are reparsed.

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

## settings.save
Saves a table of configuration settings to a file.

### Definition
```ts
function settings.save(options : table)
```

### Parameters

**options** *table*
> The table that contains the configuration options to save.

<br/><br/>

## settings.settings_change
An event that triggers when the configuration options are reparsed, currently on account login and account logout.

### Definition
```ts
settings.settings_change : event
```

### Parameters
This event does not receive any parameters.