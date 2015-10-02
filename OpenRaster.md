This page describes the status of [OpenRaster](http://www.freedesktop.org/wiki/Specifications/OpenRaster/) support in Drawpile.

Support for ORA was added in version 0.7. It is the default format for images that have more than one layer or contain annotations. (For simple images, PNG is the default.)

Currently, version 0.0.3 of the spec is implemented, with the following exceptions:

 * Nested layer groups are not supported (TODO for some version 2.x)
 * Unimplemented composite-ops: (TODO for some version 2.x)
   * svg:overlay
   * svg:hard-light
   * svg:soft-light
   * svg:difference
   * svg:color
   * svg:luminosity
   * svg:hue
   * svg:saturation
   * svg:dst-in
   * svg:dst-out
   * svg:src-atop
   * svg:dst-atop
 * Layer selection status is not supported
 * Layer `edit-lock` status is not supported (TODO for version 2.0)
 * Image *xres* and *yres* attributes not yet supported
 * Support for layer *visibility* attribute added in version 2.0

Drawpile also uses some nonstandard extensions. The `http://drawpile.net/` namespace is used for these. The extensions are:

 * Text annotations (will be replaced by Text element once specified)

TODO

 * Implement multipage/animation support once specified

