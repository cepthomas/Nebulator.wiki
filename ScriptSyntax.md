
Syntax for Nebulator scripts. Read the corresponding section in the NProcessing project first.

# Time
Nebulator does not use traditional music time but rather a simple representation like 0.29, 28.71, 1.1/2, 19.3/16, etc.
This is referred to as Tick.Tock. Tick sort of corresponds to a beat (or whatever you mean it to be)
and Tock is 1/96 of a Tick. This does fight a bit with the midi notion of a tick but I like the poetry of it.
Also contrary to tradition, the time values are all 0-based. This all makes sense to a software engineer.

Previous incarnations used a floating point number instead of the Time class but this caused some annoying
edge conditions. The Time resolution was increased to hundredths which gives us e.g. 6.25 msec resolution
at a speed of 100. From the interwebs:  
`Generally 96 PPQ is sufficient to capture enough temporal variation. However, some musicians like to work with PPQs around 960 or more.`  
And for measurements of real drummers:  
`Gaussian distribution with a mean value 157 ms and a standard deviation of 8.7 ms.`  
The wobbler uses 3SD which is 25 msec. So, the overall precision is not ideal but still should be usable.

Some pieces work better with absolute time so scripts have access to a `now` property that supplies the number
of seconds since the start button was pressed.

Midi timing uses the Win multimedia timer. There are some inherent problems with the .NET implementations that
use simple interop. The NebTimer tightens the errors considerably without compromising by using a whole core
to do timing. Or so it seems to me. There's also a Timing Analyzer component for general purpose use.

# General

After a variable() or constant() has been defined, it can be referenced in subsequent sequences or functions in specific ways.

File, variable, constant, etc names cannot have spaces.

The rest of the file consists of various sections in mostly specific order. Note that the compiler is a single pass so
(almost) anything referenced has to be defined previously.


# Static Definitions
All values are integer, typically in the min/max midi value range.

```c#
name = constant(value)
```
Define an integer constant. Used for time definitions, default values (e.g. volume), etc.
- name: Used as reference in subsequent sections.
- value: The constant value.

```c#
variable name value
```
Define a variable. Used for dynamic things like midi control, note number, UI color, etc.
- name: Used as reference in subsequent sections.
- value: The initial integer value.

```c#
midictlin name channel controller varname
```
Define a midi input.
- name: Used as reference in subsequent sections.
- channel: Midi channel number.
- controller: The midi controller - integer or value from [ScriptDefinitions](ScriptDefinitions).
- varname: Defined variable.

```c#
midictlout name channel controller varname
```
Define a midi output.
- name: Used as reference in subsequent sections.
- channel: Midi channel number.
- controller: The midi controller - integer or value from [ScriptDefinitions](ScriptDefinitions).
- varname: Defined variable.

```c#
lever name min max varname
```
Define a lever. Levers are UI controls that appear in the left pane and can control variables.
- name: Used as reference in subsequent sections.
- min: Minimum integer value.
- max: Maximum integer value.
- varname: Defined variable.

```c#
track name channel wobvol wobtime1 wobtime2
```
A neb track is associated with a midi channel.
- name: Track name.
- channel: Midi channel number to play on.
- wobvol: Amount to vary volume by - integer or constant. Optional.
- wobtime1/2: Amount to vary time by (before/after) - integer or constant. Optional. Note - a bit wobbly still...

# Sequence Definitions
```c#
section name start lenticks
```
Section definition. A section contains all sequences defined after it until an empty line.
- name: Sequence name.
- start: Which tick to start playing the sequences.
- lenticks: Overall length in Ticks - integer or constant.

```c#
track sequence1, sequence2, ....
```
The sequences to be played in the section.
  - track: Name of the pertinent track.
  - seqquence(s): Names of the sequences to play.

```c#
sequence name lenticks
```
Sequence definition. A sequence contains all elements defined after it until an empty line.
- name: Sequence name.
- lenticks: Overall length in Ticks - integer or constant.

```c#
when which volume dur
```
Sequence element definition.
- when: When to play the element in the sequence, in Tick.Tock format.
- which: Element definition can take several forms:
    - F4 - Named note with octave.
    - F4.dim7 - Named chord from [ScriptDefinitions](ScriptDefinitions) or user settings.
    - SideStick - Drum name from [ScriptDefinitions](ScriptDefinitions).
    - 57 - Midi note number.
    - x---x---x---x--- - a pattern of on (x) or not on (-) in sixteenth notes. Useful for drums.
    - Name of a defined function - executed at when.
- volume: Note volume - integer or constant.
- dur: Optional duration in Tick.Tock format e.g. 2.08. Drums and functions don't use duration.


# Script Functions
These are optional for UI and real time midi manipulation.  
Everything not part of the definitions above is considered C# code. The compiler adds in the surrounding boilerplate
and compiles the whole mess in memory where it executes.  

See [ScriptApiNeb](ScriptApiNeb) and [ScriptApiUi](ScriptApiUi) for all supported functions and the example files.  

One oddity is handlers for defined variable value changes. For instance:
```c#
variable MODN 0;
lever -10 10 MODN;

// This gets called when MODN changes.
public void On_MODN()
{
    println("MODN changed to", MODN);
}
```

# Script Classes
Classes are supported (see scale.neb) with one caveat. Because of the design of C# (unlike java/processing), some hoops had to be jumped through to allow defined classes access to script properties and functions. It's not ideal but (for now at least) you need to use a qualification `s.`:
```c#
class klass
{
    public void DoIt(int val)
    {
        s.println("DoIt got:", val);
    }
```
