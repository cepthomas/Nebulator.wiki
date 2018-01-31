
# Editing
Rather than spending the effort on a built-in script editor, I figured it would be easier
for you to use your favorite external text editor. Nebulator will watch for changes
you make and indicate that recompile is needed.  

I use Sublime - you can associate .neb files with .cs for pretty-close syntax coloring by:  
  `View -> Syntax -> Open all with current extension as C#`

# Midi Loopback
If you are using a DAW on the same machine as this app, you need a virtual midi loopback. [loopMIDI](http://www.tobias-erichsen.de/software/loopmidi.html) works well with [Reaper](https://www.reaper.fm/) for me. 
One oddity is that it seems that I need to run Nebulator once before starting Reaper. Even then, Reaper will give an error which doesn't seem to matter.
