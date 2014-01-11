Since version 0.8.2, Drawpile can record the drawing session for later stroke-by-stroke playback.

## Recording

To record a session, select the _Record..._ entry from the _File_ menu. If the whole session history is still in memory, the recording will start from the beginning. Otherwise, the recording will start with a snapshot of the current state. The symbol in the right corner of the status bar will change to indicate that the recording is in progress. Stop the recording by clicking on _Stop recording_ from the file menu. The recording will also stop cleanly if you close the window.

## Playback

To play back a recording, open the file as any other image file. A player control dialog will pop up:

[[screenshot_play_recording.png|align=center]]

There are three buttons that control playback: play/pause, step and step stroke. Clicking the play button will toggle automatic playback mode. Step button will play back a single event. Step stroke will quickly skip to the end of the current or next stroke.

Automatic playback speed can be adjusted with the dial on the left. The max pause box lets you set the maximum pause between strokes. (Drawpile records pauses in drawing as well.)

## Video export

Clicking on the rightmost button will pop up a dialog to configure video export.

Currently, only "Image series" export format is supported. This means you must use a separate video editing program to turn the sequence of frames to a video file. This is also the preferred format if you intend on post-processing the frames, as there is no quality loss if you choose a lossless image format like PNG.

Press OK to start the video export.

If you click on the little ▾ arrow next to the export button you will see a menu with the options _Save frame_, _Autosave_ and _Configure_. The Autosave option is checked by default. It means a frame will be automatically saved every time the playback is advanced. Clicking on the button itself will manually export a frame. Uncheck Autosave if you want full control over the output.

Usually, the steps to export a recording are simply:

* Open recording
* Press video export button and set export settings
* Press play button

### Video encoding tips

Convert image sequence to a video using [ffmpeg](http://ffmpeg.org/):

    $ ffmpeg -f image2 -i video_%05d.png -r 25 output.mpg

Convert image sequence to an animated gif using [ImageMagick](http://www.imagemagick.org/):

    $ convert video_*.png video.gif
    
    [[export_hello.gif]]

## Known shortcomings

* Pauses in playback are not exported to video
* Direct to video export is not yet implemented
* Seeking backwards is not yet implemented
