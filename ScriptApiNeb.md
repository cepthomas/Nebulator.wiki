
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

Midi timing uses the Win multimedia timer. There are some inherent problems with the .NET implementations that use simple interop. The MmTimerEx tightens the errors considerably without compromising a whole core to do timing. Or so it seems to me. There's also a TimingAnalyzer component for general purpose use.

## Devices and Protocols
Midi and OSC are supported by Nebulator (or at least reasonable subsets). When creating IO with `createController()` and
`createChannel()`, the devName parameter identifies the protocol of interest:
- Midi in or out port you have installed on your computer as `MIDI:my keys`.
- OSC outputs as `OSC:127.0.0.1:1234` where `127.0.0.1` is the endpoint IP and `1234` is the port number.
- OSC inputs as `OSC:1234` where `1234` is the local port number.
- `VKEY:` is used to create a virtual keyboard on the screen.

The help button will show you the devices on your computer.

## Musical Notes
The specification of notes (single, chord tones, scale notes) accomodates several flavors. Note numbers are the midi
values but in floating point to support microtonal.
- "F4" - Named note with octave.
- "F4.o7" - Named chord from [ScriptDefinitions](ScriptDefinitions).
- "F4.MY_CHORD" - Named chord from a script `createNotes()`.
- "MY_SCALE" - Named scale from a script `createNotes()`.
- SideStick - Drum name from [ScriptDefinitions](ScriptDefinitions).
- 57 - Midi note number. Can be a double for microtonal support.

## New Types
Nebulator introduces a few new types to support music construction. They are not meant to be used directly
(aka opaque references) but created at start and passed around to the actual functions. It will make
more sense when looking at the example code.

```c#
NVariable COL1;
NChannel DRUMS;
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
double now
```
Seconds since playing started. Read only.

```c#
double speed
```
Nebulator speed in Ticks per minute - roughly equivalent to BPM. Read/write.

```c#
int volume
```
Nebulator master volume. Read/write.

```c#
int tocksPerTick
```
Tock subdivision. Currently fixed at 96. Read only.

## Callback Functions
These can be overridden in the user script.

```c#
virtual void setupNeb()
```
Called once to initialize Nebulator stuff. Note: This function has to return before you can call any of the send() functions.

```c#
virtual void setupNeb2()
```
Called if you need to do something with devices after they have been created.

```c#
virtual void step()
```
Called every Tock.

## Variables
NVariables contain the data of interest as an integer. They can be bound to control inputs and outputs
or to note inputs.

```c#
NVariable createVariable(string name, double value, double min, double max, Function handler)
```
Create a variable. Used for dynamic things like control, note number, UI color, etc.
- name: For display in the UI.
- value: The initial value.
- min: Minimum value.
- max: Maximum value.
- handler: Callback function when value changes.

```c#
double NVariable.Value
```
Used to get or set the actual value stored in the variable. Setting it triggers the handler function.

## Input
These interface to control I/O, UI widgets, etc. They are bound to a NVariable.

```c#
void createController(string devName, int channelNum, int controlId, NVariable bound)
```
Create a controller input. Note that `Virtual Keyboard` always uses channelNum of 0.
- devName: Associated IO device name. Must start with `MIDI:` or `OSC:` or `VKEY:`.
- channelNum: Associated channel.
- controlId: The controller id - integer or value from [ScriptDefinitions](ScriptDefinitions). It can also be `NoteControl` to use
      keyboard notes as a controller. The value will then be positive for note on and negative for note off.
- bound: Defined NVariable.

```c#
void createLever(NVariable bound)
```
Create a lever. Levers are UI controls that appear in the left pane and can control variables.
- bound: Defined NVariable.

```c#
void createMeter(NVariable bound, int type)
```
Create a meter. Meters are UI controls that appear in the left pane and display values of variables.
- bound: Defined NVariable.
- type: One of Linear, Log, ...

## Output

```c#
NChannel createChannel(string name, string devName, int channelNum)
```
An NChannel is essentially an output comm channel.
- name: For display in the UI.
- devName: Associated IO device name. Must start with `MIDI:` or `OSC:` or `SYNTH:`.
- channelNum: Channel number to play on.

```c#
void setWobbler(NChannel channel, double volMax, double volMin = 0, double timeMin = 0, double timeMax = 0)
```
You can set some random variations for the channel.
- channel: Associated channel.
- the rest: optional values to set between 0.0 and 1.0. Set to 0 to ignore.

## Script Functions
Call these from inside your script.

```c#
NSequence createSequence(int length)
```
Create a sequence of notes.
- length: Overall length in Ticks.

```c#
NSequence.Add(double when, object which, double volume, double dur)
```
Add notes, chords, user functions to a sequence.
- when: When to play the element in the sequence, in Tick.Tock format.
- which: Element definition can take several forms:
    - One of [Notes](#notes).
    - x---x---x---x--- - a pattern of on (x) or not on (-) in sixteenth notes. Useful for drums.
    - Name of a defined function - executed at when.
- volume: Note volume. Normalized to 0.0 - 1.0.
- dur: Optional duration in Tick.Tock format e.g. 2.08. Drums and functions don't use duration.

```c#
NSection createSection(string name, int start, int length)
```
Create a section.
- name: For display in the UI.
- start: Which tick to start playing the sequences.
- length: Overall length in Ticks.

```c#
NSection.Add(NChannel channel, NSequence[] seqs)
```
Add the sequences to be played in the section.
- channel: Associated channel.
- seqs: Created sequence(s) to play.

```c#
void sendNote(NChannel channel, object note, double vol, double dur)
```
Send a note immediately. Respects solo/mute. Adds a note off to play after dur time.
- channel: Channel to send it on - from a channel definition.
- note: One of [Notes](#notes). Named notes and chords need quotes.
- vol: Note volume. Normalized to 0.0 - 1.0.
- dur: How long it lasts in Tick.Tock or Time object representation.

```c#
void sendNoteOn(NChannel channel, double note, double vol)
```
Send a note on immediately. Respects solo/mute. Doesn't add note off.
- channel: Channel to send it on - from a channel definition.
- note: Numbered note. Floating point to support OSC and Synth.
- vol: Note volume. Normalized to 0.0 - 1.0.

```c#
void sendNoteOff(NChannel channel, double note)
```
Send a note off immediately.
- channel: Channel to send it on - from a channel definition.
- note: Numbered note. Floating point to support OSC and Synth.

```c#
void sendController(NChannel channel, int ctl, double val)
```
Send a controller immediately. Not used for Synth.
- channel: Channel to send it on - from a channel definition.
- ctl: Controller from [Script Definitions](ScriptDefinitions) or const() or simple integer.
- val: Controller value.

```c#
void sendPatch(NChannel channel, int patch)
```
Send a midi patch immediately. Really only needed if using the windows GM.
- channel: Channel to send it on - from a channel definition.
- patch: Instrument from [Script Definitions](ScriptDefinitions) or const() or simple integer.

Windows GM drum kits:
- Standard = 0
- Room = 8
- Power = 16
- Electronic = 24
- TR-808 = 25
- Jazz = 32
- Brush = 40
- Orchestra = 48
- SFX = 56

```c#
void sendSequence(NChannel channel, NSequence seq)
```
Send a sequence immediately.
- channel: Channel to send it on - from a Channel definition.
- seq: Which defined Sequence to send.

```c#
void createNotes(string name, string parts)
```
Define a group of notes for use as a note, or in a chord or scale.
- name: Reference name.
- note: List of [notes](#notes).

```c#
double[] getNotes(string note)
```
Convert the argument into numbered notes.
- note: One of [Notes](#notes). Needs double quotes.
- returns: Array of notes or empty if invalid.

```c#
double[] getScaleNotes(string scale, string key)
```
Get an array of scale notes.
- scale: One of the named scales from ScriptDefinitions.md or defined in `notes`.
- key: Note name and octave.
- returns: Array of notes or empty if invalid.
