
A place to store notes that don't fit anywhere else, like inside my head.

# Editing Scripts
- Rather than spending the effort on a built-in script editor, I figured it would be easier for you to use your favorite external text editor. The application will watch for changes you make and indicate that recompile is needed.  
- I use Sublime - you can associate .neb files with .cs for pretty-close syntax coloring by:  
  `View -> Syntax -> Open all with current extension as C#`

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
- VS2017 occasionally exhibits some bizarre behavior during debug. Per the interwebs, disabling the Diagnostic Tools option in the debug settings appears to help.
- Disable these warnings: IDE1006, CS1591.
- After some update, these appeared:
  `warning MSB3277: Found conflicts between different versions of "System.IO.Compression" that could not be resolved.`
  Commenting out the redirect in the .proj file fixed that... shouldn't have.


# Midi Playing
There a couple of options for playing midi locally.

- Since the built-in Windows GM player sounds terrible, you can replace it with [virtualmidisynth](https://coolsoft.altervista.org/en/virtualmidisynth) and your favorite soundfont.
- If you are using a DAW for sound generation, you can use a virtual midi loopback like [loopMIDI](http://www.tobias-erichsen.de/software/loopmidi.html) to send to it.
