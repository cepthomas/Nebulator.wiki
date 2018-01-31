
Script API to support Nebulator functionality. It's modelled after the Processing UI API.

# Nebulator Handlers 
These can be overridden in the user script.

```c#
step()
```
Called every Tock.


# Nebulator Properties
```c#
int tocksPerTick
```
Tock subdivision. Currently fixed at 96. Read only.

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
bool playing
```
Neb step clock is running. Read only.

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

# Nebulator Functions
```c#
void sendMidiNote(track, note, vol, dur)
```
Send a midi note immediately. Respects solo/mute. Adds a note off to play after dur time.
  - track: Track to send it on - from a track definition.
  - note: See note in [ScriptSyntax](ScriptSyntax). Named notes and chords need double quotes.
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
  - val: +- notes.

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
  - note: String note as in [ScriptSyntax](ScriptSyntax). Need double quotes.
  - returns: Array of notes or empty if invalid.

```c#
int[] getScaleNotes(string scale, string key)
```
Get an array of scale notes.
  - scale: One of the named scales from ScriptDefinitions.md.
  - key: Note name and octave.
  - returns: Array of notes or empty if invalid.
