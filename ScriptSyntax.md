
Syntax for Nebulator scripts. It's very C#-like.

# The Files
See the Examples directory for material while perusing this.

File | Description
---- | -----------
declarative.neb | Source file showing example of sequence and loop definitions.
algorithmic.neb | Source file showing example of creating notes by script functions.
utils.neb | Example of a library file.
*.nebp | Storage for dynamic stuff. This is created and managed by the application and not generally manually edited.
temp\*.cs | Generated C# files which are compiled and executed.
declarative.mp3 | A bit of some generated sound (not music!) using my DAW with good instruments and lots of reverb. I like lots of reverb.

# Time
Nebulator does not use traditional music time but rather a simple representation like 0.25, 28.75, 1.1/2, 19.3/16, etc.
This is referred to as Tick.Tock. Tick sort of corresponds to a beat (or whatever you mean it to be)
and Tock is one hundredth of a Tick. This does fight a bit with the midi notion of a tick
but I like the poetry of it. Also contrary to tradition, the time values are all 0-based. This all makes sense
to a software engineer.

Previous incarnations used a floating point number instead of the Time class but this caused some annoying
edge conditions. The Time resolution was increased to hundredths which gives us e.g. 6.25 msec resolution
at 100 bpm. From the interwebs: `Generally 96 PPQ is sufficient to capture enough temporal variation. 
However, some musicians like to work with PPQs around 960 or more.` And for measurements of real drummers:
`Gaussian distribution with a mean value 157 ms and a standard deviation of 8.7 ms.` The wobbler uses 3SD which is 25 msec.
So, the overall precision is not ideal but still should be useful.

The speed (inverse of tempo) setting on the main UI is the number of seconds per Tick - meaning bigger is slower.

Realtime timing uses the Win multimedia timer. There are some inherent problems with the .NET implementations that
use simple interop. The NebTimer tightens the errors considerably without compromising by using a whole core
to do timing. Or so it seems to me. There's also a Timing Analyzer component for general purpose use.

# General
Double slash `//` is used for comments.  

After a var() or const() has been defined, it can be referenced in subsequent sequences or functions in specific ways.

File, variable, const, etc names cannot have spaces.

The rest of the file consists of various sections in mostly specific order. Note that the compiler is a single pass so
anything referenced has to be defined previously.

# Include
A simple include mechanism is supplied in lieu of the Processing import. It's pretty much an insert-whole-file-body-here,
no wildcard support. Tries absolute path first, then relative to current. It needs to be specified before contents 
are referenced.
```c#
include(utils.neb);
```

# Variable and Constant Definitions
All values are integer, typically in the min/max midi value range.

```c#
const(name, value)
```
Define an integer constant. Used for time definitions, default values (e.g. volume), etc.
- name: Used as reference in subsequent sections.
- value: The constant value.

```c#
var(name, value)
```
Define a variable. Used for dynamic things like midi control, note number, UI color, etc.
- name: Used as reference in subsequent sections.
- value: The initial integer value.

```c#
midiin(channel, controller, varname)
```
Define a midi input.
- channel: Midi channel number.
- controller: The midi controller - integer or value from [ScriptDefinitions](ScriptDefinitions).
- varname: Defined var.

```c#
midiout(channel, controller, varname)
```
Define a midi output.
- channel: Midi channel number.
- controller: The midi controller - integer or value from [ScriptDefinitions](ScriptDefinitions).
- varname: Defined var.

```c#
lever(min, max, varname)
```
Define a lever. Levers are UI controls that appear in the left pane and can control vars.
- min: Minimum integer value.
- max: Maximum integer value.
- varname: Defined var.

```c#
patch(channel, inst)
```
Define a patch (optional). They get sent once at beginning. Really only needed if using the windows GM.
- channel: Midi channel number.
- inst: The midi instrument - integer or value from [ScriptDefinitions](ScriptDefinitions).

# Music Sequence Definitions
```c#
track(name, channel, wobvol, wobtime1, wobtime2)
```
A neb track is associated with a midi channel. It contains all loops defined after it until
the next non-loop() statement.
- name: Track name.
- channel: Midi channel number to play on.
- wobvol: Amount to vary volume by - integer or const. Optional.
- wobtime1/2: Amount to vary time by (before/after) - integer or const. Optional. Note - a bit wobbly still...

```c#
seq(name, lenticks)
```
Sequence definition. A sequence contains all notes defined after it until the next non-note() statement.
- name: Sequence name.
- lenticks: Overall length in Ticks - integer or const.

```c#
note(when, which, volume, dur)
```
Note definition.
- when: When to play the note in the sequence, in Tick.Tock format.
- which: Note definition can take several forms:
    -   F.4 - Named note with octave.
    -   F.4.dim7 - Named chord from [ScriptDefinitions](ScriptDefinitions) or user settings.
    -   SideStick - Drum name from [ScriptDefinitions](ScriptDefinitions).
    -   57 - Midi note number.
- volume: Note volume - integer or const.
- dur: Optional duration in Tick.Tock format e.g. 2.08. Drums don't use duration.

```c#
loop(starttick, endtick, seqname)
```
A loop is one instance of a seq. A loop is played continuously in the track until endtick is reached.
- starttick: When to start the loop - integer or const.
- endtick: When to stop the loop - integer or const.
- seqname: Which sequence to play.


# Script Functions
These are optional for UI and real time midi manipulation.  
Everything not part of the definitions above is considered C# code. The compiler adds in the surrounding boilerplate
and compiles the whole mess in memory where it executes.  

See [ScriptApiNeb](ScriptApiNeb) and [ScriptApiUi](ScriptApiUi) for all supported functions and the example files.  

One oddity is handlers for value changes by defined vars.
```c#
var(MODN, 0);
lever(-10, 10, MODN);

// This gets called when MODN changes.
public void On_MODN()
{
    print("MODN changed to {0}", MODN);
}
```
