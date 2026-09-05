# Effects

<img src="https://raw.githubusercontent.com/criso2hd-alt/thor-electro-7/main/docs/wiki/panel-effects.png" width="220" align="right">

A shared master effects chain applied to **all three engines** together. Signal flows: engines → **FX1** → **EQ** → **Drive** → **Compressor** → (Delay + Reverb sends) → **Limiter** → out.

## FX 1

One modulation slot. Pick an effect, then shape it with **Rate** and **Depth**:

| Type | What it does |
|---|---|
| **OFF** | Bypass. |
| **Tremolo** | Rhythmic volume pulsing. |
| **Auto-Pan** | Sweeps the sound left↔right. |
| **Wah** | Sweeping band-pass "wah" — great on clav and synth. |
| **Phaser** | Swirly notches moving through the sound. |
| **Chorus** | Thickens and widens (lush on piano/pad). |
| **Flanger** | Jet-plane whoosh. |

- **FX Rate** = speed of the effect · **FX Depth** = how strong it is.

## Delay

A stereo **ping-pong** echo (bounces left/right).

| Control | What it does |
|---|---|
| **ON** | Enable the delay. |
| **FREE / 1/4 / 1/8 / 3/16 / 1/16** | Echo timing. The note-value options **lock to the song tempo**; **FREE** uses the Time knob instead. |
| **DLY Time** | Echo time (used in FREE mode). |
| **Feedback** | How many repeats — high values = long trailing echoes. |
| **DLY Tone** | Darkens each repeat so echoes fade naturally. |
| **DLY Mix** | Wet/dry balance. |

## Reverb

A convolution reverb (its "room" is generated from the Decay setting).

| Control | What it does |
|---|---|
| **Reverb Decay** | Size/length of the space — small room → huge hall. |
| **Pre-Delay** | A short gap before the reverb starts (adds clarity/depth). |
| **Reverb Mix** | Wet/dry balance. |

## Master EQ / Dyn

Final polish on the whole mix:

| Control | What it does |
|---|---|
| **EQ Low / Mid / High** | Three-band tone shaping. |
| **Comp** | Compressor amount — evens out the level and adds punch/glue. |
| **Drive** | Tube-style saturation — from gentle warmth to grit. |

> A brick-wall **limiter** sits at the very end automatically, so pushing Drive/Comp won't cause harsh digital clipping.

### Try this
- **Widen a pad:** **Chorus** (slow Rate, medium Depth) + **Reverb** with long Decay.
- **Dub echoes:** Delay **ON**, division **3/16**, Feedback high, Tone down a bit.
- **Glue a layered stack:** a little **Comp**, gentle **EQ High** lift, a hint of **Drive**.
