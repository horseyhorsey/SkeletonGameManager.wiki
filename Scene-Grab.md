
----------

Uses Ffmpeg = Path to ffmpeg root is set in the UI's .config file. `C:\ffmpeg\`

App looks under the plaftform. `C:\ffmpeg\x86\ffmpeg.exe`

#### This view is to speed up process of using / getting Video ready to use with SkeletonGame.

## Usage ##

Drag / Drop a video file onto the media window. 

*Note: The media element uses Windows Media Player so maybe not all of your clips will play.*

Set In / Out markers and then the Plus button to add trim to the Video Process.

----------

## Processing ##

- Each clip must have a name to export. 
- Specify whether to include video / audio.
- Resize to Dmd = Doesn't care about aspect ratio, only really use this if you're not worried.
- Specify the output type of audio. Ogg is default.
- Split and Copy = This option will separate the Audio / Video and copy to the correct assets folders. This was  all I needed :)
- Preset dropdown = List of presets shipped with FFMpeg to use on the conversion. Some are much slower and / or faster than others at processing.

Assets are processed to a temp folder in:

	C:\p-roc\games\YourGame\assets\temp\myconversion.mp4


----------


![text](img/scenegrab.jpg)