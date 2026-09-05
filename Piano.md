# Piano

<img src="https://raw.githubusercontent.com/criso2hd-alt/thor-electro-7/main/docs/wiki/panel-piano.png" width="200" align="right">

Five instruments in one engine. **Grand** plays **real recordings** of a Yamaha C5 grand (the [Salamander Grand Piano](https://github.com/nbrosowsky/tonejs-instruments), CC-BY) — a proper acoustic grand tone, not a model. **Upright** is a physically-modeled string. **Rhodes** and **Wurlitzer** are FM electric pianos with tine/bark character and tremolo. **Clav** is a plucked, filtered clavinet.

> The Grand's samples load in the background the first time you power on (about a second on a good connection). Until they're ready, Grand notes use a synthesized fallback that sounds a little "plucked" — that's expected for the first moment only.

## Instrument select

**GRAND · UPRIGHT · RHODES · WURLI · CLAV** — pick one. The two macro knobs below **change their labels and behaviour** to match the instrument, so the same two knobs shape each one appropriately.

## The two macro knobs (contextual)

| Instrument | Knob 1 (X1) | Knob 2 (X2) |
|---|---|---|
| **Grand** | **String Damp** — overall brightness of the sampled tone (soft & mellow → bright & open) | **Resonance** — length of the release tail when you lift a key |
| **Upright** | **String Damp** — how quickly notes decay (bright & ringing → soft & muted) | **Resonance** — soundboard/body resonance |
| **Rhodes** | **Bell** — level of the metallic tine "bell" transient | **Body** — tone/sustain fullness |
| **Wurli** | **Bark** — overdrive/growl as you dig in | **Trem** — built-in tremolo depth |
| **Clav** | **Tone** — brightness of the plucked filter | **Snap** — pickup attack "snap" |

## Bass EQ / Treble EQ

Simple shelf tone controls to warm up or brighten any of the instruments.

## Damper Pedal LED

Lights while a sustain pedal (MIDI CC64) is held. On Grand/Upright, releasing the pedal also adds a subtle **damper thump**, like a real piano.

## Piano Level

Output level of the piano engine in the overall mix.

### Try this
- **Classic Rhodes:** RHODES, **Bell** around 50–60%, add **Tremolo** or **Chorus** in [[Effects]] and a little reverb.
- **Gritty Wurli:** WURLI, push **Bark** up and add a touch of **Drive** — great for funk and soul.
- **Funk clav:** CLAV, **Snap** high, then turn on **Wah** in [[Effects]] for the wah-clav sound.
- **Intimate grand:** GRAND, **String Damp** low (long sustain), **Resonance** up, gentle reverb.
