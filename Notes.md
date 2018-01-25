
A place to store notes that don't fit anywhere else, like inside my head.


# Midi Loopback
If you are using a DAW on the same machine as this app, you need a virtual midi loopback. 
[loopMIDI](http://www.tobias-erichsen.de/software/loopmidi.html) works well with [Reaper](https://www.reaper.fm/) for me. 
One oddity is that it seems that I need to run Nebulator once before starting Reaper. Even then,
Reaper will give an error which doesn't seem to matter.

# Windows Key Handling
How windows handles key presses. For example Shift+A produces:
- KeyDown: KeyCode=Keys.ShiftKey, KeyData=Keys.ShiftKey | Keys.Shift, Modifiers=Keys.Shift
- KeyDown: KeyCode=Keys.A, KeyData=Keys.A | Keys.Shift, Modifiers=Keys.Shift
- KeyPress: KeyChar='A'
- KeyUp: KeyCode=Keys.A
- KeyUp: KeyCode=Keys.ShiftKey
Also note that Windows steals TAB, RETURN, ESC, and arrow keys so they are not currently implemented.

# Windows Mouse Handling
Mouse events occur in the following order:
- MouseEnter
- MouseMove
- MouseHover / MouseDown / MouseWheel
- MouseUp
- MouseLeave

Also this sequence?
- MouseDown
- Click
- MouseClick

# Graphics Processing
The app uses the builtin GDI+. While it is a bit primitive it seems to work ok for now.
I messed with SharpDx and OpenTk and WPF but didn't see a really significant boost. Probably my
GPU is less than stellar, or those packages default to GDI+ in the background. Anyways, for now
it remains GDI+... good enough. Besides it's supposed to be a sound app, not a visual one.
I did make a change to a GDI++ buffered model per this [graphics tool](http://kynosarges.org/WpfPerformance.html)... that helped.
