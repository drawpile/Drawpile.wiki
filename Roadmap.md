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
 * Add a "pause" command (sent by the server to clients.) Needed for soft-reset. (Alternative: replace penmove with drawdabs)
 * Add a "reset please" command to allow the server to select the client for autoreset
 * Add tiered session and layer access controls: guest/authenticated/trusted/operator
 * Trusted flag: assignable by operators.
 * Add option to limit access to selection tool

## Feature brainstorming

Ideas for future features. Feel free to add your own here!

* Chat widget themes
* Spectator mode: non-participating clients.
* Scripting support for custom chat commands, etc.
* Configurable canvas shortcut keys (ctrl, alt, space, etc.)
* [Animation Timeline that stores keyframes in layers](https://github.com/callaa/Drawpile/issues/275)
