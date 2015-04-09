Drawpile has (or will have) some rudimentary tools for creating simple animations, such as animated storyboards or small game sprites. See also the help page for [[session recording|Help: Recording and video export]] to see how to generated videos of the drawing progress.

## Workflow

Since Drawpile is primarily a collaborative drawing program and not an animation package, the features are aimed towards simple animations, such as animated storyboards, that many people can work on together, which can later be finished with proper animation software.

For this reason, Drawpile does not have support for frames as first-class concepts. Instead, layers are used as frames. Right now, this means layers cannot be used for their usual purpose when creating animations, but this will be fixed in the future (post 2.0) when support for layer groups will be added.

### Layer view modes

To make working with individual frames easier, special layer view modes can be used:

* Solo: show only the selected layer
* Solo + BG: show only the selected layer and the background (bottom) layer
* Onionskin: show selected layer plus a few layers from below with decreasing opacity
* Onionskin + BG: like regular onionskin, but background layer is shown with full opacity

### Feature TODO list

* <del>Onionskin layer view mode: show current layer and neighbouring layers with decreasing opacity</del>
* <del>Export layers as animation. This feature will re-use the recording video exporter, but will compile the video from the image layers.</del>
* Animation preview window
* Select next/previous layer shortcuts
* Animated GIF export. Useful for small animations. This feature will be usable with session recordings too.

See also issue [#180](/callaa/Drawpile/issues/180) for more ideas.
