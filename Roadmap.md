Versions 0.7.x:
* Layer and OpenRaster support (released: 0.7.0)
* Layer blending modes (released: 0.7.1)
* Indirect drawing (released: 0.7.1)
* Copy&paste support (released: 0.7.2)

Versions 0.8.x:
* Undo/redo support (released: 0.8.0)
* Session recording (released: 0.8.2)
* Video export from session recording (released: 0.8.2)
* Stroke smoothing to compensate jittery mouse/tablet input (released: 0.8.3)
* Stylus pressure response curve editing (released: 0.8.3)
* Indexed recordings (released: 0.8.6)

Versions 0.9.x:
* Multiserver (released: 0.9.0)
* Session hibernation (released: 0.9.2)
* Translations (now supported)

Version 1.0.0:
* Stable protocol
* Stable version with ports for Windows and OSX

## Unsorted TODO list

* Pasted image rotation

## Feature brainstorming

Ideas for future features. Feel free to add your own here!

* New paint engine (GEGL? OpenGL based painting?)
* Chat widget themes
* Spectator mode: non-participating clients.
* Mobile client with QML based UI
* QML based UI for desktop client using Qt Quick Controls?
* Scripting support for custom chat commands, etc.
* Protocol redesign
  * Better separation of meta and command messages: Move most of the ACL logic to the client (e.g. checking of per layer access controls.) This would allow the server to treat command messages as opaque data and could support multiple client versions at once. It will also simplify the server, since it will not have to track the session state at all anymore.
  * Semi-trusted servers: if the server does not need to be able to parse command messages, they can be encrypted. Derive two keys from session password: one for encrypting the messages and other to use as the session login password.
