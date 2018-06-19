# Windower Development Wiki

This wiki is intended for addon developers. It gives an overview over the available API developers can use to write addons and to contribute to library/service development.

### Architecture

The architecture for Lua modules differs significantly from previous Windower versions. Up until Windower 4 there used to be a powerful core (often called *hook*), inaccessible to addon developers. It provided much of the base functionality that was then used by plugins, written by the Windower team.

The hook contained common base functionality, shared by all plugins. The plugins used that to write custom user-facing code. They enjoyed a trove of features, from memory access to packet manipulation, as well as any existing C++ libraries they wanted to load.

One of those plugins was LuaCore, which itself was able to run multiple Lua addons. Those were written not just by the Windower team, but by anyone who wanted to contribute. They also enjoyed a core set of shared features in their own Lua libraries, as well the chosen functions that LuaCore exposed to them directly.

Windower 5 is a significant shift away from that architecture. It still has a core (now called *core*) which handles all of the internal features, hooking game functions and providing a basic Lua interface. However, its set of features was stripped significantly compared to Windower 4's hook. Instead the Lua modules were designed from the start to be much more powerful than before, so much of the core's old functionality could actually be implemented in those. So powerful even, that there was no need for C++ plugins. This meant that compared to Windower 4's architecture the overall design was much simpler - there is only the core and packages.

There are three main reasons why packages are so much more powerful than the addons in Windower 4. First is that they have direct memory access. They can scan memory signatures, find runtime game data, read and write to it. The second reason is that they have access to the Win32 API through LuaJIT's `ffi` module. This means it can access native Win32 functions that are normally only accessible through native code. This allows them to do things you could only do in plugins in Windower 4, and sometimes even only in hook. And the last major reason is data sharing - Windower 5 allows packages to share data with each other in a simple fashion. This avoids having to hold duplicate data between multiple addons, which significantly reduces memory usage. Addon developers can use this to share any data they want.

### Packages

Packages come in three different types:
1. Addons
2. Libraries
3. Services

#### Addons

Addon packages are much like addons in Windower 4. They contain actual user-facing functionality (such as adding new commands, modifying/injecting packets, display information on-screen, etc.). They are what most addon developers will be interested in, since, well, they develop them.

#### Libraries

Library packages are again, much like the library modules in Windower 4. They contain code that may be used by multiple addons. As such the code they contain is generalized and helps addon developers to not have to reimplement common code fragments.

#### Services

Services are a special kind of addon - they are not loaded on demand, but on program start and they keep running throughout. They are designed to be small and do only trivial work (usually data gathering), with a high availability in mind. They share data and trigger events among libraries and addons.