# Getting Started

## 1. Open it

- **Easiest:** go to **https://thor-electro-7.pages.dev**.
- **From the source files:** because browsers restrict audio/MIDI on `file://`, serve the folder over HTTP instead of double-clicking `index.html`:
  ```bash
  python -m http.server 8000
  # then open http://localhost:8000
  ```

## 2. Power on

You'll see a **power button** on the splash screen. Click it (or press `Enter`/`Space`).

> **Why the click?** Browsers only allow audio to start after a real user gesture, and MIDI access is requested at the same moment. This is normal and required — nothing is wrong.

## 3. Choose how you'll play

You can use any or all of these at once:

| Method | How |
|---|---|
| **MIDI keyboard** | Connect it over USB **before or after** powering on, and click **Allow** when the browser asks for MIDI access. |
| **Computer keyboard** | Lower row `Z S X D C V G B H N J M , . /` = one octave; upper row `Q 2 W 3 E R …` = the octave above. `-` / `=` shift octaves. Hold **Shift** for softer notes. |
| **On-screen keyboard** | Click and drag across the keys at the bottom. |

## 4. Pick a sound

Use the **◀ PROGRAM ▶** arrows in the top bar to flip through 17 ready-made sounds (organs, pianos, synth patches). Or switch on **ORGAN / PIANO / SYNTH** yourself and start turning knobs — see the panel pages for what everything does.

## 5. Record an idea

Press `R` (or the ● button) to arm recording, then play — the [[Sequencer]] captures it into a loop you can edit in the piano roll.

---

**Stuck?** The most common first-time issues (no sound, MIDI not detected, a note that won't stop) are all covered in **[[Troubleshooting]]**.
