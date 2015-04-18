Drawpile has (or will have) some rudimentary tools for creating simple animations, such as animated storyboards or small game sprites. See also the help page for [[session recording|Help: Recording and video export]] to see how to generated videos of the drawing progress.

## Workflow

Since Drawpile is primarily a collaborative drawing program and not an animation package, the features are aimed towards simple animations, such as animated storyboards, that many people can work on together, which can later be finished with proper animation software.

For this reason, Drawpile does not have support for frames as first-class concepts. Instead, layers are used as frames. Right now, this means layers cannot be used for their usual purpose when creating animations, but this will be fixed in the future (post 2.0) when support for layer groups will be added.

### Layer view modes

To make working with individual frames easier, special layer view modes can be used:

* Solo: show only the selected layer
* Onionskin: show selected layer plus a few layers from above and below with decreasing opacity. Layers above will be tinted blue and those below red.

Both Solo and Onionskin modes will use the bottom-most layer as the background if "use
background layer" option is enabled in the preferences.

### Animation preview

Select the *Flipbook* item from the *View* menu to open the animation preview window.

When "Use background layer" is checked, the bottom-most layer is treated as the background
for the animation rather than a frame.

### Feature TODO list

* Animated GIF export. Useful for small animations. This feature will be usable with session recordings too.

See also issue [#180](/callaa/Drawpile/issues/180) for more ideas.
