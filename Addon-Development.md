This page assumes you have read and understood the previous pages:
- [Background and Architecture](Background-and-Architecture)
- [Windower Data Locations](Windower-Data-Locations)
- [Code Standards and Guidelines](Code-Standards-and-Guidelines)

## Create a new addon

Go to the packages folder and create a new folder with the name of your addon. The folder needs at least two files:
```
addon_name/
|- addon_name.lua
|- manifest.xml
```

The manifest needs to look like this:
```xml
<package>
  <name>whatever</name>
  <version>1.0.0.0</version>
  <type>addon</type>
  <dependencies>
    <dependency>lib_a</dependency>
    <dependency>lib_b</dependency>
  </dependencies>
</package>
```

The `name` element must match the addon name. The `version` needs at least the major and minor version, optionally also the revision and build numbers. The `type` needs to be `addon`. Other known values for packages are `library` and `service`, but they deserve their own development guides as they follow some different rules. This page will focus only on addon development.

The `dependencies` element is used to define other libraries and services this addon relies on. Ideally services should not be accessed by addons at all, only by libraries written specifically for them, so this should really only list libraries that the addon depends on.

Only the libraries defined as other packages need to be listed as dependencies. Internal libraries like `command` and `ui` do not need to be listed as dependencies and are always available.

Note that the manifest is loaded only once. If, during development, you add a new dependency you will need to reset the packages internally using the `/reset packages` command. After that you can reload. This goes for creating new addons as well, so if you only now created it and are already in-game, type `/reset packages` and then you can load your addon by typing `/load <addon_name>`.

