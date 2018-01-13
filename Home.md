
# Usage
- Currently this runs only in VS2017, using all the goodness of C#7. No installer yet, it's a build-it-yerself for now. Eventually a Wix project will be created.
- Left pane is the UI input/output.
- Right pane is log and midi tracing. Note that tracing has an impact on performance so use it only when necessary.
- Main toolbar has global transport control.
- Basically open a .neb file, press compile, then run.
- Settings and log are in C:\Users\<user>\AppData\Local\Nebulator.

# Editing
Rather than spending the effort on a built-in script editor, I figured it would be easier
for you to use your favorite external text editor. Nebulator will watch for changes
you make and indicate that recompile is needed.  

I use Sublime - you can associate .neb files with .cs for pretty-close syntax coloring by:  
  `View -> Syntax -> Open all with current extension as ...`

# Midi Loopback
If you are using a DAW on the same machine as this app, you need a virtual midi loopback. 
[loopMIDI](http://www.tobias-erichsen.de/software/loopmidi.html) works well with [Reaper](https://www.reaper.fm/) for me. 
One oddity is that it seems that I need to run Nebulator once before starting Reaper. Even then,
Reaper will give an error which doesn't seem to matter.
