With version 1.0 now out, development continues in two branches: The **master** branch is the main development branch which will become version 2.0. The **stable-1.x** branch is for version 1.x.x releases.

## Version 2.x roadmap

Version 2.1

 * Improved paint engine (mypaint brushes?)
 * Encrypted sessions (maybe later?)

Version 2.?

 * Alternative Tablet PC UI
 * QtQuick based canvas
 * Improved brush engine?

## Protocol change TODO list

 * New command: PutTile { layer, row, col, repeat, (color|image)}: a fast and efficient alternative to PutImage to use when filling layers.
 * A `flags` bitfield for LayerAttributes command.

## Feature brainstorming

Ideas for future features. Feel free to add your own here!

* New paint engine (GEGL? OpenGL based painting?)
* Chat widget themes
* Spectator mode: non-participating clients.
* Scripting support for custom chat commands, etc.
* Configurable canvas shortcut keys (ctrl, alt, space, etc.)
* [Animation Timeline that stores keyframes in layers](https://github.com/callaa/Drawpile/issues/275)
