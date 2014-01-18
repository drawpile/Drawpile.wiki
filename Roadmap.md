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
* Indexed recordings

Versions 0.9.x:
* Polish and stability
* Translations

Version 1.0.0:
* Stable version with ports for Windows and OSX

## Unsorted TODO list

Miscellaneous features that will be implemented before 1.0.0 release.

* Better subpixel brush rendering (currently small brushes look ugly)
* <del>"Paste from file" action</del>
* <del>"Remove empty annotations" action</del>
* <del>Use QKeySequenceEdit for shortcut editing (if Qt 5.2 is available)</del>
* <del>Serverside session history limit (adjustable): snapshot generation needs more testing!</del>
* <del>UI for granting operator privileges to users</del>
* <del>Local locking of hidden layers</del>
* <del>Show remote user cursor positions</del>
* Send streampos message every time there is enough data in the queue to warrant it
* <del>Canvas resizing</del>
* Ffmpeg (?) integration for direct to video export
* <del>Quick color picking with ctrl+click</del>
* <del>Zoom with ctrl+stylus button</del>
* "Pause here" marker for recordings

## Feature brainstorming

Ideas for future features. Feel free to add your own here!

* New paint engine (GEGL? OpenGL based painting?)
* Encrypted connections using TLS
* Multiserver (single server hosting multiple persistent sessions)
* Chat widget themes
* Spectator mode: non-participating clients.
