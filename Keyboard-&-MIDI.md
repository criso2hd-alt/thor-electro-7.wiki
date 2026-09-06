# Keyboard & MIDI

![Keyboard](https://raw.githubusercontent.com/criso2hd-alt/thor-electro-7/main/docs/wiki/panel-keyboard.png)

## On-screen keyboard

A 61-key keyboard (C2–C7) across the bottom. Click and drag to play. Keys light up for **every** note played — whether from the mouse, your computer keys, a MIDI controller, or the sequencer.

## Octave & Transpose

At the bottom-right of the keyboard are two controls that shift the pitch of **everything you play** — MIDI keyboard, computer keys, and on-screen:

| Control | What it does |
|---|---|
| **OCTAVE  − / +** | Shift up or down by whole octaves. `-` and `=` on your computer keyboard do the same. |
| **TRANSPOSE  − / +** | Shift by single semitones (e.g. +2 to play in D while fingering C). |

The number shown is the current shift (`0` = none, `+1`, `−2`, …). Changing either control releases any notes you're holding, so nothing gets stuck.

## Computer keyboard

| Keys | Notes |
|---|---|
| `Z S X D C V G B H N J M , . /` | A chromatic octave (white + black). |
| `Q 2 W 3 E R 5 T 6 Y 7 U` | The octave above. |
| `-` / `=` | Octave down / up (same as the OCTAVE control above). |
| Hold **Shift** | Play softer (lower velocity). |

## MIDI keyboard

Connect over USB and click **Allow** when the browser requests MIDI access. Supported:

| Message | Effect |
|---|---|
| **Note on/off + velocity** | Plays all enabled engines; velocity affects piano/synth dynamics. |
| **Pitch bend** | Bends the synth (±2 semitones). |
| **Mod wheel (CC1)** | Adds **vibrato to the synth** — a dedicated ~5.5 Hz pitch LFO that opens up as you push the wheel (up to ~1 semitone). It's a synth modulator, so roll it while a **synth** sound is playing (e.g. *Fat Saw Lead*); it doesn't affect the organ or piano. |
| **Sustain pedal (CC64)** | Holds **piano and synth** notes until you release the pedal, and lights the Damper LED. The organ ignores it — like a real organ. |
| **All-notes-off (CC120/123)** | Panic — silences everything. |

### Full-screen tip
Press **⛶** in the top bar, connect your controller, and you've got a clean, full-screen instrument — the on-screen keyboard mirrors what you play.

### Browser support
Web MIDI works in **Chrome** and **Edge** (and Chromium browsers). Safari and Firefox may not expose Web MIDI — you can still play with the mouse and computer keys. See **[[Troubleshooting]]** if your device isn't detected.
