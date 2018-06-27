
Support for Nebulator sound functionality. It's modelled after the Processing API.

# Nebulator Specific

## Time
Before delving into the rest, some explanation of Nebulator time is needed. Nebulator does not use traditional music time but rather a simple representation like 0.29, 28.71, etc. This is referred to as Tick.Tock. Tick sort of corresponds to a beat (or whatever you mean it to be) and Tock is 1/96 of a Tick. This does fight a bit with the midi notion of a tick but I like the poetry of it. Also contrary to tradition, the time values are all 0-based. This all makes sense to a software engineer.

Previous incarnations used a floating point number instead of the Time class but this caused some annoying edge conditions. The Time resolution was increased to hundredths which gives us e.g. 6.25 msec resolution at a speed of 100. From the interwebs:  
`Generally 96 PPQ is sufficient to capture enough temporal variation. However, some musicians like to work with PPQs around 960 or more.`  
As for measurements of real drummers:  
`Gaussian distribution with a mean value 157 ms and a standard deviation of 8.7 ms.`  
The wobbler uses 3SD which is 25 msec. So, the overall precision is not ideal but still should be usable.

Some pieces work better with absolute time so scripts have access to a `now` property that supplies the number of seconds since the start button was pressed.

Midi timing uses the Win multimedia timer. There are some inherent problems with the .NET implementations that use simple interop. The NebTimer tightens the errors considerably without compromising a whole core to do timing. Or so it seems to me. There's also a TimingAnalyzer component for general purpose use.

## Musical Notes
The specification of notes (single, chord tones, scale notes) accomodates several flavors.
- "F4" - Named note with octave.
- "F4.o7" - Named chord from [ScriptDefinitions](ScriptDefinitions).
- "F4.MY_CHORD" - Named chord from a script `notes`.
- "MY_SCALE" - Named scale from a script `notes`.
- SideStick - Drum name from [ScriptDefinitions](ScriptDefinitions).
- 57 - Midi note number.

## New Types
Nebulator introduces a few new types to support music construction. They are not meant to be used directly
(aka opaque references) but created at start and passed around to the actual functions. It will make
more sense when looking at the example code.

```c#
NVariable COL1;
NTrack DRUMS;
NSequence DRUMS_SIMPLE;
NSection PART1;
```
## Properties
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
Nebulator master volume. Read/write.

```c#
bool winGm
```
Indicates using internal synth.

```c#
int tocksPerTick
```
Tock subdivision. Currently fixed at 96. Read only.

## Callback Functions
These can be overridden in the user script.

```c#
virtual void setupNeb()
```
Called once to initialize Nebulator stuff.

```c#
virtual void step()
```
Called every Tock.

## Variables
NVariables contain the data of interest as an integer. They can be bound to control inputs and outputs.

```c#
NVariable createVariable(string name, int value)
```
Create a variable. Used for dynamic things like control, note number, UI color, etc.
- name: For display in the UI.
- value: The initial integer value.

```c#
int NVariable.Value
```
Used to get or set the actual value stored in the variable.

```c#
NVariable.Changed event
```
Hook an event handler to changes in the Value.

## Control Points
These interface to control I/O, UI widgets, etc. They are bound to a NVariable.

```c#
void createControllerIn(NTrack track, int controller, NVariable bound)
```
Create a control input.
- track: Associated track.
- controller: The controller - integer or value from [ScriptDefinitions](ScriptDefinitions).
- bound: Defined NVariable.

```c#
void createControllerOut(NTrack track, int controller, NVariable bound)
```
Create a control output.
- track: Associated track.
- controller: The controller - integer or value from [ScriptDefinitions](ScriptDefinitions).
- bound: Defined NVariable.

```c#
void createPitchIn(NTrack track, NVariable bound)
```
Create a pitch input.
- track: Associated track.
- bound: Defined NVariable.

```c#
void createPitchOut(NTrack track, NVariable bound)
```
Create a pitch output.
- track: Associated track.
- bound: Defined NVariable.

```c#
void createNoteIn(NTrack track, NVariable bound)
```
Create a handler for input notes.
- track: Associated track.
- bound: Defined NVariable.


```c#
void createLever(int min, int max, NVariable bound)
```
Create a lever. Levers are UI controls that appear in the left pane and can control variables.
- min: Minimum integer value.
- max: Maximum integer value.
- bound: Defined NVariable.

## Dynamic Entities
These can be used to assemble sequences of notes.

```c#
NTrack createTrack(string name, int channel, int wobvol, int wobbefore, int wobafter)
```
A NTrack is associated with a midi channel.
- name: For display in the UI.
- channel: Midi channel number to play on.
- wobvol/wobbefore/wobafter: Amount to vary volume and time by. Optional.

```c#
NSequence createSequence(int length)
```
Create a sequence.
- length: Overall length in Ticks.

```c#
NSequence.Add(float when, object which, int volume, float dur)
```
Add notes, chords, user functions to a sequence.
- when: When to play the element in the sequence, in Tick.Tock format.
- which: Element definition can take several forms:
    - One of [Notes](#notes).
    - x---x---x---x--- - a pattern of on (x) or not on (-) in sixteenth notes. Useful for drums.
    - Name of a defined function - executed at when.
- volume: Note volume - integer or constant.
- dur: Optional duration in Tick.Tock format e.g. 2.08. Drums and functions don't use duration.

```c#
NSection createSection(string name, int start, int length)
```
Create a section.
- name: For display in the UI.
- start: Which tick to start playing the sequences.
- length: Overall length in Ticks.

```c#
NSection.Add(NTrack track, NSequence[] seqs)
```
Add the sequences to be played in the section.
- track: Associated track.
- seqs: Created sequence(s) to play.

## Script Functions
Call these from inside your script.

```c#
void sendNote(NTrack track, object note, int vol, float dur)
```
Send a note immediately. Respects solo/mute. Adds a note off to play after dur time.
- track: Track to send it on - from a track definition.
- note: One of [Notes](#notes). Named notes and chords need quotes.
- vol: Note volume. If 0, sends NoteOff instead.
- dur: How long it lasts in Tick.Tock or Time object representation. If 0.0 doesn't add a subsequent NoteOff so the script can control it directly.

```c#
void sendController(NTrack track, int ctl, int val)
```
Send a controller immediately.
- track: Track to send it on - from a track definition.
- ctl: Controller from [Script Definitions](ScriptDefinitions) or const() or simple integer.
- val: Controller value.

```c#
void sendPatch(NTrack track, int patch)
```
Send a midi patch immediately. Really only needed if using the windows GM.
- track: Track to send it on - from a track definition.
- patch: Instrument from [Script Definitions](ScriptDefinitions) or const() or simple integer.

```c#
void modulate(NTrack track, int val)
```
Modify all notes on the track.
- track: Which Track to affect - from a Track definition.
- val: +- steps.

```c#
void playSequence(NTrack track, NSequence seq)
```
Send a sequence immediately.
- track: Track to send it on - from a Track definition.
- seq: Which defined Sequence to send.

```c#
void createNotes(string name, string parts)
```
Define a group of notes for use as a note, or in a chord or scale.
- name: Reference name.
- note: List of [notes](#notes).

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
