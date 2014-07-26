Drawpile can record a drawing session for later stroke-by-stroke playback.

## Recording

To record a session, select the _Record..._ entry from the _File_ menu. If the whole session history is still in memory, the recording will start from the beginning. Otherwise, the recording will start with a snapshot of the current state. The symbol in the right corner of the status bar will change to indicate that the recording is in progress. Stop the recording by clicking on _Stop recording_ from the file menu. The recording will also stop cleanly if you close the window.

As of 0.9.4, compressed recordings may be made in .dprecz/.gz format by using the appropriate extension when saving. (Custom-compiled versions of Drawpile with the full version of KArchive also support .bz2 and .xz.)

## Playback

To play back a recording, open the file as any other image file. A player control dialog will pop up:

[[screenshot_play_recording.png|align=center]]

The dial on the left controls playback speed. Playback is toggled using the play button. The next two buttons step the recording forward either a single event or a single whole stroke.

When the *stop on markers* box is checked, playback will automatically pause when a marker is encountered. Markers can be added during the session or by using the *Mark* button in the playback dialog. Markers added during playback will be lost unless saved into the recording using the *Filter* feature.

Generating an *index* will allow you to jump forward and backward to any position on the recording by double clicking on the timeline or by jumping to a marker.

Compressed recordings may not be indexed, nor does the playback progress bar work with them.

## Filtering

Filtering allows you to filter away unwanted parts of a recording, such as pauses, undone actions and selected events.

Individual events from the timeline can be marked for removal by clicking on them.

## Video export

Clicking on the *Export video* button will pop up a dialog to configure video export.

Two export types are supported: Image series and video.

Image series is the best choice if you want plan on postprocessing. Ffmpeg is used for direct video export.

When *autosave* is checked, a frame is automatically exported whenever playback is advanecd. Note during autoplay mode, pauses are exported as well! If you do not want pauses in the video, set max. pause to 0.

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

## Known issues

* Video export with soundtrack does not fully work yet
* Playback does not stop on blue markers even when "stop on markers" is checked

