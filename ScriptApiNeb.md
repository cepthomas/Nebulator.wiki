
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
int tick
```
Current Nebulator Tick. Read only.

```c#
int tock
```
Current Nebulator Tock. Read only.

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


# Nebulator Functions
```c#
void sendMidiNote(track, note, vol, dur)
```
Send a midi note immediately. Respects solo/mute.
  - track: Track to send it on - from a track definition.
  - note: See note in [ScriptSyntax](ScriptSyntax).
  - vol: Note volume.
  - dur: How long it lasts in Tick.Tock format e.g. 2.08.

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
void modulate(Track track, int val)
```
Modify all notes on the track.
  - track: Which track to affect - from a track definition.
  - val: +- notes.
