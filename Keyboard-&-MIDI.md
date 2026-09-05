# Keyboard & MIDI

![Keyboard](https://raw.githubusercontent.com/criso2hd-alt/thor-electro-7/main/docs/wiki/panel-keyboard.png)

## On-screen keyboard

A 61-key keyboard (C2–C7) across the bottom. Click and drag to play. Keys light up for **every** note played — whether from the mouse, your computer keys, a MIDI controller, or the sequencer.

The **OCT** indicator (top-right of the keys) shows the octave your **computer keyboard** is mapped to; `-` and `=` shift it down/up.

## Computer keyboard

| Keys | Notes |
|---|---|
| `Z S X D C V G B H N J M , . /` | A chromatic octave (white + black). |
| `Q 2 W 3 E R 5 T 6 Y 7 U` | The octave above. |
| `-` / `=` | Shift the playable octave down / up. |
| Hold **Shift** | Play softer (lower velocity). |

## MIDI keyboard

Connect over USB and click **Allow** when the browser requests MIDI access. Supported:

| Message | Effect |
|---|---|
| **Note on/off + velocity** | Plays all enabled engines; velocity affects piano/synth dynamics. |
| **Pitch bend** | Bends the synth (±2 semitones). |
| **Mod wheel (CC1)** | Adds vibrato to the synth. |
| **Sustain pedal (CC64)** | Holds piano and synth notes; lights the Damper LED. |
| **All-notes-off (CC120/123)** | Panic — silences everything. |

### Full-screen tip
Press **⛶** in the top bar, connect your controller, and you've got a clean, full-screen instrument — the on-screen keyboard mirrors what you play.

### Browser support
Web MIDI works in **Chrome** and **Edge** (and Chromium browsers). Safari and Firefox may not expose Web MIDI — you can still play with the mouse and computer keys. See **[[Troubleshooting]]** if your device isn't detected.
