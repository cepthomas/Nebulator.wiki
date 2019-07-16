
Support for Nebulator sound functionality. It's modelled after the Processing API.

# Nebulator Specific

## Time
Before delving into the rest, some explanation of Nebulator time is needed. Nebulator does not use traditional music time but rather a simple representation like 0.29, 28.71, etc. This is referred to as Tick.Tock. Tick sort of corresponds to a beat (or whatever you mean it to be) and Tock is 1/96 of a Tick. This does fight a bit with the midi notion of a tick but I like the poetry of it. Also contrary to tradition, the time values are all 0-based. This all makes sense to a software engineer.

Previous incarnations used a floating point number instead of the Time class but this caused some annoying edge conditions. The Time resolution was increased to hundredths which gives us e.g. 6.25 msec resolution at a speed of 100. From the interwebs:  
`Generally 96 PPQ is sufficient to capture enough temporal variation. However, some musicians like to work with PPQs around 960 or more.`  
As for measurements of real drummers:  
`Gaussian distribution with a mean value 157 ms and a standard deviation of 8.7 ms.`  
The wobbler uses 3SD which is 25 msec. So, the overall precision is not ideal but still should be usable.

Some pieces work better with absolute time so scripts have access to a `Now` property that supplies the number of seconds since the start button was pressed.

Midi timing uses the Win multimedia timer. There are some inherent problems with the .NET implementations that use simple interop. The MmTimerEx tightens the errors considerably without compromising a whole core to do timing. Or so it seems to me. There's also a TimingAnalyzer component for general purpose use.

## Devices and Protocols
Midi and OSC are supported by Nebulator (or at least reasonable subsets). When creating IO with `CreateController()` and
`CreateChannel()`, the devName parameter identifies the protocol of interest:
- Midi in or out port you have installed on your computer as `MIDI:my keys`.
- OSC outputs as "OSC:127.0.0.1:1234" where `127.0.0.1` is the endpoint IP and `1234` is the port number.
- OSC inputs as "OSC:1234" where `1234` is the local port number.
- "VKEY:" is used to create a virtual keyboard on the screen.

The help button will show you the devices on your computer.

## Musical Notes
The specification of notes (single, chord tones, scale notes) accomodates several flavors. Note numbers are the midi
values but as `double` to support microtonal.
- "F4" - Named note with octave.
- "F4.o7" - Named chord from [ScriptDefinitions](ScriptDefinitions).
- "F4.MY_CHORD" - Named chord from a script `CreateNotes()`.
- "MY_SCALE" - Named scale from a script `CreateNotes()`.
- SideStick - Drum name from [ScriptDefinitions](ScriptDefinitions).
- 57 - Midi note number. Can be a double for microtonal support.

## Warnings
Do not call any of the SendXXX() functions while in the Setup() function. The channels are not created
until the Setup2() function.

## New Types
Nebulator introduces a few new types to support music construction. They are not meant to be used directly
(aka opaque references) but created at start and passed around to the actual functions. It will make
more sense when looking at the example code.

```c#
NVariable vColor;
NChannel chDrums;
NSequence seqDrumsVerse;
```

## Properties
```c#
bool Playing
```
Indicates that sound is playing. Read only.

```c#
Time StepTime
```
Current Nebulator step time object. Read only.

```c#
int Tick
```
Current Nebulator Tick. Read only.

```c#
int Tock
```
Current Nebulator Tock. Read only.

```c#
double Now
```
Seconds since playing started. Read only.

```c#
double Speed
```
Nebulator speed in Ticks per minute - roughly equivalent to BPM. Read/write.

```c#
int Volume
```
Nebulator master volume. Read/write.

```c#
int TocksPerTick
```
Tock subdivision. Currently fixed at 96. Read only.

## Callback Functions
These can be overridden in the user script.

```c#
public override void Setup()
```
Called once to initialize Nebulator stuff.

```c#
public override void Setup2()
```
Called if you need to do something with devices after they have been created which happens after Setup() returns.

```c#
public override void Step()
```
Called every Tock.

## Variables
NVariables contain the data of interest as a double. They can be bound to control inputs and outputs
or to note inputs.

```c#
NVariable CreateVariable("name", value, min, max, Function handler)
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
void CreateController("devName", channelNum, controlId, boundVar)
```
Create a controller input. Note that `VKEY` (Virtual Keyboard) always uses channelNum of 1.
- devName: Associated IO device name. Must start with `MIDI:` or `OSC:` or `VKEY:`.
- channelNum: Associated channel. Uses midi 1-16.
- controlId: The controller id - integer or value from [ScriptDefinitions](ScriptDefinitions). It can also be
  `NoteControl` to use keyboard notes as a controller. The value will then be positive for note on and
  negative for note off.
- boundVar: Defined NVariable.

```c#
void CreateLever(boundVar)
```
Create a lever. Levers are UI controls that can control variables.
- boundVar: Defined NVariable.

```c#
void CreateDisplay(boundVar, type)
```
Create a meter. Meters are UI controls that display values of variables.
- boundVar: Defined NVariable.
- type: One of Linear, Log, Chart.

## Output

```c#
NChannel CreateChannel("name", "devName", channelNum, isdrums)
```
An NChannel is essentially an output comm channel.
- name: For display in the UI.
- devName: Associated IO device name. Must start with `MIDI:` or `OSC:`.
- channelNum: Channel number to play on.
- isdrums: Optional flag to automatically add a short duration to each note.

```c#
void SetWobbler(channel, volMax, volMin = 0, timeMin = 0, timeMax = 0)
```
You can set some random variations for the channel.
- channel: Associated NChannel.
- the rest: optional values to set between 0.0 and 1.0. Set to 0 to ignore.

## Sequences and Sections
A composition is comprised of NSections each of which has one or more NSequences.
You first create your sequences like this:
```c#
NSequence CreateSequence(length, name, elements[]);
```
Create a sequence of notes.
- length: Overall length in measures.
- name: Optional.
- elements: 1 to N descriptors of what to play when. This can take several forms:
    - { when, which, volume, dur }
    - { when, drum, volume }
    - { when, function, volume }
    - { pattern, which, volume, dur }
    - { pattern, drum, volume }
        - when: When to play the element in the sequence, in Tick.Tock format.
        - which/drum: One of [Notes](#notes).
        - volume: Note volume. Normalized to 0.0 - 1.0.
        - dur: Optional duration in Tick.Tock format e.g. 2.08. Drums and functions don't use duration.
        - function: Name of a defined function - executed at when.
        - pattern: describes a sequence of notes, kind of like a piano roll. `1 to 9` starts a note which is held 
          for subsequent `-`. The note is ended with any other character than `-`. `|`, `.` and ` ` are ignored, 
          used for visual assist only. These are particularly useful for drum patterns.

A nonsensical example:
```c#
NSequence seqKeysChorus = CreateSequence(2, "Keys Chorus", new NSequenceElements
{
    { 0.00, "F4",  0.7,  0.32 },
    { "|7--     7--     |7--     7--     |", "G4.m7", KEYS_VOL, 1.2 },
    { 1.00,  RideCymbal1,  DRUM_VOL },
    { 1.32,  "B4.m7",  0.7,  0.32 },
    { 1.60, MyAlgoFunc, 0.8 },
});
```

Then you group sequences into sections, typically things live verse, chorus, bridge, etc.
```c#
void CreateSection(length, name, elements[]);
```
Create a defined section.
- length: Overall length in measures.
- name: Displayed in time control while playing.
- elements: 1 to N descriptors of which sequences to play - { channel, mode, sequences[] }
    - channel: pertinent channel
    - mode: Once or Loop for the length
    - sequences: 1 to N sequences to play sequentially

An example:
```c#
CreateSection(4, "Middle", new NSectionElements
{
    { chKeys,  Loop,  seqKeysChorus },
    { chDrums, Loop,  seqDrumsVerse },
    { chBass,  Loop,  seqBassVerse  },
    { chSynth, Once,  seqAlgo,  seqEmpty, seqDynamic, seqEmpty }
});
```

## Script Functions
Call these from inside your script.

```c#
void SendNote(channel, note, vol, dur)
```
Send a note immediately. Respects solo/mute. Adds a note off to play after dur time.
- channel: Channel to send it on - from a NChannel definition.
- note: One of [Notes](#notes). Named notes and chords need quotes.
- vol: Note volume. Normalized to 0.0 - 1.0. 0.0 means note off.
- dur: How long it lasts in Tick.Tock or Time object representation.

```c#
void SendNoteOn(channel, note, vol)
```
Send a note on immediately. Respects solo/mute. Doesn't add note off.
- channel: NChannel to send it on - from a channel definition.
- note: Numbered note. Floating point to support OSC.
- vol: Note volume. Normalized to 0.0 - 1.0.

```c#
void SendNoteOff(channel, note)
```
Send a note off immediately.
- channel: NChannel to send it on - from a channel definition.
- note: Numbered note. Floating point to support OSC.

```c#
void SendSequence(channel, seq) 
```
Send a sequence immediately.
- channel: NChannel to send it on - from a Channel definition.
- seq: Which defined NSequence to send.

```c#
void SendController(channel, ctl, val)
```
Send a controller immediately.
- channel: NChannel to send it on - from a channel definition.
- ctl: Controller from [Script Definitions](ScriptDefinitions) or const() or simple integer.
- val: Controller value.

```c#
void SendPatch(channel, patch)
```
Send a midi patch immediately. Really only needed if using the windows GM.
- channel: NChannel to send it on - from a channel definition.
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
void CreateNotes("name", "parts")
```
Define a group of notes for use as a note, or in a chord or scale.
- name: Reference name.
- note: List of [notes](#notes).

```c#
double[] GetChordNotes("note")
```
Convert the argument into numbered notes.
- note: One of [Notes](#notes).
- returns: Array of notes or empty if invalid.

```c#
double[] GetScaleNotes("scale", "key")
```
Get an array of scale notes.
- scale: One of the named scales from ScriptDefinitions.md or defined in `notes`.
- key: Note name and octave.
- returns: Array of notes or empty if invalid.

## Debugging
```c#
void Print(params object[] args)
```
