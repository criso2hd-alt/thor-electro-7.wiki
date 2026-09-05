# Troubleshooting

Quick fixes for the most common issues. If none of these help, open your browser console (**F12 → Console**) and note any red error text.

## No sound at all
- **Did you click "power on"?** Audio can't start until you click the power button (or press `Enter`/`Space`). Browsers require this gesture.
- **Is an engine switched on?** At least one of **ORGAN / PIANO / SYNTH** in the top bar must be lit.
- **Master Volume** (and the engine's own **Level** knob) up?
- Check your computer's output device/volume, and that the browser tab isn't muted (right-click the tab → Unmute).

## The splash screen won't go away
Click directly on the round **power button**. If it still won't dismiss, you're probably on a `file://` page where audio failed to start — serve it over HTTP instead:
```bash
python -m http.server 8000   # then open http://localhost:8000
```

## My MIDI keyboard isn't detected
- Use **Chrome or Edge** — Web MIDI isn't available in some browsers (notably Safari, and Firefox unless enabled).
- **Allow** the MIDI permission prompt. If you dismissed it, reload and accept.
- Prefer the **hosted HTTPS site** (https://thor-electro-7.pages.dev) — Web MIDI is restricted on some `file://` pages.
- Plug the controller in, then reload the page so it's picked up. Watch the **MIDI LED** in the top bar — it flickers when messages arrive.
- Make sure no other app (a DAW, another browser tab) has exclusive control of the device.

## A note keeps playing / won't stop (stuck note)
- Press **Esc** — this is **panic** (all notes off). On MIDI, your controller's "all notes off" also works.
- This was a known bug in an early build and has been fixed: note-off now always releases every engine. If you still hit it, please open the console (F12) and share the exact error text so it can be traced to your specific controller.

## One engine is silent but others work
- That engine's switch in the top bar must be **lit**, and its **Level** knob up.
- **Organ silent?** Make sure the drawbars aren't all at 0 — you need at least the `8′` bar up to hear the fundamental.
- **Synth silent?** Check the **Amp Env** — a zero Sustain with a long note, or Amp **Level** down, can make it inaudible.

## The delay or reverb doesn't seem to do anything
- **Delay** must be switched **ON**, with **Feedback** and **Mix** above zero.
- **Reverb** is always available — raise **Reverb Mix** and **Decay** to hear it.
- Very short/plucky sounds show effects less; hold a note or play a stab to hear the tail.

## The layout looks cramped or things scroll
- The instrument is designed to **fill the screen** — press **⛶** (full-screen) in the top bar.
- On short laptop screens the busiest column (**Synth**) may scroll a little internally; that's expected. Bigger/taller windows show everything at once.
- Use the **⇄** button to move the sequencer/keyboard pane to whichever side you prefer.

## My sound reset / a weird sound loaded
- Your last settings save automatically to **your browser's local storage**. Clearing site data, using private/incognito mode, or a different browser starts fresh from the default sound.
- Loading a **factory program** replaces the current settings — step back with **◀ PROGRAM** or reload if you didn't mean to.

## Audio crackles or stutters
- Close heavy background tabs/apps — the synthesis runs in real time on your CPU.
- Lots of held notes with **Unison** on is the heaviest case; reduce polyphony or turn Unison off.
- A stable, recent Chrome/Edge gives the best audio performance.

## Still stuck?
Open an issue on the [repository](https://github.com/criso2hd-alt/thor-electro-7/issues) with your browser, OS, MIDI device, and any console error text.
