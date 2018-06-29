Windower 5 supports several types of packages:
1. [Addons](#addons)
1. [Libraries](#libraries)
1. [Services](#services)

## Addons

Addon packages are much like addons in Windower 4. They contain actual user-facing functionality (such as adding new commands, modifying/injecting packets, display information on-screen, etc.). They are what most addon developers will be interested in, since, well, they develop them.

## Libraries

Library packages are again, much like the library modules in Windower 4. They contain code that may be used by multiple addons. As such the code they contain is generalized and helps addon developers to not have to reimplement common code fragments.

## Services

Services are a special kind of addon - they are not loaded on demand, but on program start and they keep running throughout. They are designed to be small and do only trivial work (usually data gathering), with a high availability in mind. They share data and trigger events among libraries and addons.