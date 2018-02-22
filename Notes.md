
A place to store notes that don't fit anywhere else, like inside my head.

# Editing Scripts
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

# Visual Studio
- VS2017 occasionally exhibits some bizarre behavior doing debug. Per the interwebs, disabling the Diagnostic Tools option in the debug settings appears to help.
- Disable these warnings: IDE1006, CS1591.
