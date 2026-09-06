# Sequencer

![Sequencer](https://raw.githubusercontent.com/criso2hd-alt/thor-electro-7/main/docs/wiki/panel-sequencer.png)

An **8-track** pattern sequencer with tight, lookahead-scheduled timing, per-track recording, and a full **piano-roll** editor. Each track can play a different engine and even store its own sound.

## Transport & song controls

| Control | What it does |
|---|---|
| **▶ / ■ / ●** | Play-pause, stop, record-arm. |
| **METRO** | Metronome click while playing. |
| **CNT-IN** | One bar of count-in before recording starts. |
| **REPLACE / OVERDUB** | Recording mode: overwrite the armed track, or add new notes on top of it. |
| **Position readout** | Current `bar.beat.sixteenth`. |
| **TEMPO** | Song speed (BPM). Also re-syncs tempo-locked delay. |
| **SWING** | Shuffle/swing feel on off-beats. |
| **Bars (2 / 4 / 8 / 16)** | Loop length. |
| **Grid (1/16, 1/8, 1/8T, 1/4)** | Snap resolution for drawing and quantizing. |
| **AUTO-Q** | Automatically quantize notes as you record them. |
| **UNDO / REDO / QUANTIZE / DELETE** | Editing commands (also on the keyboard). |
| **NEW / EXPORT / IMPORT** | Start fresh, or save/load the whole song as a `.json` file you can keep or share. |

## Track strips

The column of track strips — one per track (8 to start). Use **+ ADD TRACK** at the bottom of the column to add more, up to **16**. Click a strip to **arm** it (that's the track you record into and edit in the roll). Each strip has:

| Element | What it does |
|---|---|
| **Colour dot + name** | Track identity. **Double-click the name** to rename. |
| **SYN / PNO / ORG** | Which engine this track plays. Click to cycle. |
| **M** | Mute. |
| **S** | Solo. |
| **↓ (capture)** | Snapshot the **current full sound** into this track, so each track can have its own patch. **Shift-click the strip** to reload that stored sound. |
| **✕** | Clear the track's notes. |

## Piano roll

The grid where notes live. The armed track's notes are solid; other tracks show as faint ghosts; a playhead sweeps during playback.

| Action | Result |
|---|---|
| **Drag on empty grid** | Draw a note (drag right to set its length). |
| **Double-click empty grid** | Add a note at the current grid size. |
| **Drag a note** | Move it in pitch and time. |
| **Drag a note's right edge** | Resize (change length). |
| **Right-click / double-click a note** | Delete it (right-drag erases across many). |
| **Shift-drag** | Marquee-select; **Shift-click** toggles a single note in/out of the selection. |
| **Velocity lane** (bottom strip) | Drag to set the loudness of notes under the cursor or selection. |
| **Mouse wheel** | Scroll through pitches. **Ctrl + wheel** zooms the row height. |

Handy shortcuts while editing: `Ctrl+Z/Y` undo/redo · `Ctrl+A` select all · `Ctrl+D` duplicate · `L` quantize · `Delete` remove · `Alt+↑/↓` transpose · `Alt+←/→` nudge.

### Try this
- Set **Grid = 1/16**, **AUTO-Q on**, arm track 1, hit `R`, and play a drum-like bassline — it snaps perfectly.
- Give track 2 a different sound: arm it, dial a pad on the [[Synth]], press the **↓** capture button, and now that track plays the pad while track 1 keeps its bass.
- Add a little **SWING** for a human, grooving feel.
