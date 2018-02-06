
A place to store notes that don't fit anywhere else, like inside my head.

# Time
Nebulator does not use traditional music time but rather a simple representation like 0.29, 28.71, 1.1/2, 19.3/16, etc. This is referred to as Tick.Tock. Tick sort of corresponds to a beat (or whatever you mean it to be) and Tock is 1/96 of a Tick. This does fight a bit with the midi notion of a tick but I like the poetry of it. Also contrary to tradition, the time values are all 0-based. This all makes sense to a software engineer.

Previous incarnations used a floating point number instead of the Time class but this caused some annoying edge conditions. The Time resolution was increased to hundredths which gives us e.g. 6.25 msec resolution at a speed of 100. From the interwebs:  
`Generally 96 PPQ is sufficient to capture enough temporal variation. However, some musicians like to work with PPQs around 960 or more.`  
And for measurements of real drummers:  
`Gaussian distribution with a mean value 157 ms and a standard deviation of 8.7 ms.`  
The wobbler uses 3SD which is 25 msec. So, the overall precision is not ideal but still should be usable.

Some pieces work better with absolute time so scripts have access to a `now` property that supplies the number of seconds since the start button was pressed.

Midi timing uses the Win multimedia timer. There are some inherent problems with the .NET implementations that use simple interop. The NebTimer tightens the errors considerably without compromising by using a whole core to do timing. Or so it seems to me. There's also a Timing Analyzer component for general purpose use.

# Editing
Rather than spending the effort on a built-in script editor, I figured it would be easier for you to use your favorite external text editor. Nebulator will watch for changes you make and indicate that recompile is needed.  

I use Sublime - you can associate .neb files with .cs for pretty-close syntax coloring by:  
  `View -> Syntax -> Open all with current extension as C#`

# Midi Loopback
If you are using a DAW on the same machine as this app, you need a virtual midi loopback. [loopMIDI](http://www.tobias-erichsen.de/software/loopmidi.html) works well with [Reaper](https://www.reaper.fm/) for me. 
One oddity is that it seems that I need to run Nebulator once before starting Reaper. Even then, Reaper will give an error which doesn't seem to matter.

# Graphics Processing
The app is all WinForms and uses the builtin GDI+. While it is a bit primitive it seems to work ok for now. I messed with SharpDx and OpenTk and WPF but didn't see a really significant boost. Probably my GPU is less than stellar, or those packages default to GDI+ in the background. Anyways, for now it remains GDI+... good enough. I did make a change to use a GDI++ buffered model per this [graphics tool](http://kynosarges.org/WpfPerformance.html)... that helped.

# Windows Key Handling
How windows handles key presses. For example Shift+A produces:
- KeyDown: KeyCode=Keys.ShiftKey, KeyData=Keys.ShiftKey | Keys.Shift, Modifiers=Keys.Shift
- KeyDown: KeyCode=Keys.A, KeyData=Keys.A | Keys.Shift, Modifiers=Keys.Shift
- KeyPress: KeyChar='A'
- KeyUp: KeyCode=Keys.A
- KeyUp: KeyCode=Keys.ShiftKey
Also note that Windows steals TAB, RETURN, ESC, and arrow keys so they are not currently implemented.

# Windows Mouse Handling
From (https://docs.microsoft.com/en-us/dotnet/framework/winforms/mouse-events-in-windows-forms).

Mouse events occur in the following order:
- MouseEnter
- MouseMove
- MouseHover / MouseDown / MouseWheel
- MouseUp
- MouseLeave

MouseDown sequence looks like this:
- MouseDown
- Click
- MouseClick
- MouseUp
