
Support for Nebulator functionality. It's modelled after the Processing API.

# Nebulator Specific

## Time
Before delving into the rest, some explanation of Nebulator time is needed. Nebulator does not use traditional music time but rather a simple representation like 0.29, 28.71, 1.1/2, 19.3/16, etc. This is referred to as Tick.Tock. Tick sort of corresponds to a beat (or whatever you mean it to be) and Tock is 1/96 of a Tick. This does fight a bit with the midi notion of a tick but I like the poetry of it. Also contrary to tradition, the time values are all 0-based. This all makes sense to a software engineer.

Previous incarnations used a floating point number instead of the Time class but this caused some annoying edge conditions. The Time resolution was increased to hundredths which gives us e.g. 6.25 msec resolution at a speed of 100. From the interwebs:  
`Generally 96 PPQ is sufficient to capture enough temporal variation. However, some musicians like to work with PPQs around 960 or more.`  
And for measurements of real drummers:  
`Gaussian distribution with a mean value 157 ms and a standard deviation of 8.7 ms.`  
The wobbler uses 3SD which is 25 msec. So, the overall precision is not ideal but still should be usable.

Some pieces work better with absolute time so scripts have access to a `now` property that supplies the number of seconds since the start button was pressed.

Midi timing uses the Win multimedia timer. There are some inherent problems with the .NET implementations that use simple interop. The NebTimer tightens the errors considerably without compromising by using a whole core to do timing. Or so it seems to me. There's also a Timing Analyzer component for general purpose use.

## Notes
The specification of notes (single, chord tones, scale notes) accomodates several flavors.
- F4 - Named note with octave.
- F4.dim7 - Named chord from [ScriptDefinitions](ScriptDefinitions).
- F4.MY_CHORD - Named chord from a script `notes`.
- MY_SCALE - Named scale from a script `notes`.
- SideStick - Drum name from [ScriptDefinitions](ScriptDefinitions).
- 57 - Midi note number.

# File Structure
A neb file is split into two parts. The first part consists of declarative Nebulator elements and the second consists of 
script functions. The latter is indicated by a `!script` marker.

## Declarative Section

This section is used for all declarative Nebulator elements. After a variable or constant has been defined, it can be referenced in subsequent sequences or functions in specific ways.

### Static Definitions
All values are integer, typically in the min/max midi value range.

```c#
constant name value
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
notes name root note ...
```
Define a group of notes for use as a note, or in a chord or scale.
- root: The base note.
- note: Optional list of additional [notes](#notes).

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

### Sequence Definitions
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
- sequence(s): Names of the sequences to play.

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
    - One of [Notes](#notes).
    - x---x---x---x--- - a pattern of on (x) or not on (-) in sixteenth notes. Useful for drums.
    - Name of a defined function - executed at when.
- volume: Note volume - integer or constant.
- dur: Optional duration in Tick.Tock format e.g. 2.08. Drums and functions don't use duration.


## Script Functions
The rest of this section defines Processing compatible functionality that you can use in your script section.

### Properties
```c#
bool playing
```
Indicates that sound is playing. Read only.

```c#
Time stepTime
```
Current Nebulator step time object. Read only.

```c#
int tick
```
Current Nebulator Tick. Read only.

```c#
int tock
```
Current Nebulator Tock. Read only.

```c#
float now
```
Seconds since playing started. Read only.

```c#
float speed
```
Nebulator speed in Ticks per minute - roughly equivalent to BPM. Read/write.

```c#
int volume
```
Nebulator master volume - midi velocity. Read/write.

```c#
bool winGm
```
Indicates using internal synth.

```c#
int tocksPerTick
```
Tock subdivision. Currently fixed at 96. Read only.


### Callback Functions 
These can be overridden in the user script.

```c#
virtual void step()
```
Called every Tock.


### API Functions
```c#
void sendMidiNote(track, note, vol, dur)
```
Send a midi note immediately. Respects solo/mute. Adds a note off to play after dur time.
- track: Track to send it on - from a track definition.
- note: One of [Notes](#notes). Named notes and chords need quotes.
- vol: Note volume. If 0, sends NoteOff instead.
- dur: How long it lasts in Tick.Tock or Time object representation. If 0.0 doesn't add a subsequent NoteOff so the script can control it directly.

```c#
void sendMidiController(track, ctl, val)
```
Send a midi controller immediately.
- track: Track to send it on - from a track definition.
- ctl: Controller from [Script Definitions](ScriptDefinitions) or const() or simple integer.
- val: Controller value.

```c#
void sendPatch(track, patch)
```
Send a midi patch immediately. Really only needed if using the windows GM.
- track: Track to send it on - from a track definition.
- patch: Instrument from [Script Definitions](ScriptDefinitions) or const() or simple integer.

```c#
void modulate(track, val)
```
Modify all notes on the track.
- track: Which Track to affect - from a Track definition.
- val: +- steps.

```c#
void playSequence(track, seq)
```
Send a sequence immediately.
- track: Track to send it on - from a Track definition.
- seq: Which defined Sequence to send.

```c#
int[] getNotes(string note)
```
Convert the argument into numbered notes.
- note: One of [Notes](#notes). Needs double quotes.
- returns: Array of notes or empty if invalid.

```c#
int[] getScaleNotes(string scale, string key)
```
Get an array of scale notes.
- scale: One of the named scales from ScriptDefinitions.md or defined in `notes`.
- key: Note name and octave.
- returns: Array of notes or empty if invalid.

### Variable Handlers
One oddity is handlers for defined variable value changes. For instance:
```c#
variable MODN 0;
lever -10 10 MODN;

// This gets called when MODN control is changed.
public void On_MODN()
{
    print("MODN changed to", MODN);
}
```
