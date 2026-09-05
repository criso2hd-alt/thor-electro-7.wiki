# Synth

<img src="https://raw.githubusercontent.com/criso2hd-alt/thor-electro-7/main/docs/wiki/panel-synth.png" width="230" align="right">

A two-oscillator **analog-modeling** synth — the classic subtractive signal path: **oscillators → filter → amplifier**, with two envelopes and an LFO shaping it. This is the most tweakable engine; here's every control.

## Oscillators

Two oscillators, each switchable between **SIN** (sine), **TRI** (triangle), **SAW** (sawtooth) and **PLS** (pulse).

| Knob | What it does |
|---|---|
| **O1 OCT** | Oscillator 1 octave, ±2. |
| **O1 SEMI** | Oscillator 1 semitone tuning, ±12. |
| **O1 LVL / O2 LVL** | Level of each oscillator. |
| **O2 DET** | Detune oscillator 2 in cents — a little makes the sound **fat**; a lot makes it wobble. |
| **SUB** | Adds a square wave one octave **below** for weight/bass. |
| **NOISE** | Blends in filtered noise (breath, wind, percussion attacks). |

### Unison
| Control | What it does |
|---|---|
| **UNISON** | Stacks **5 detuned copies** of the note for a huge supersaw. |
| **U-Detune** | How far apart the stacked voices are tuned. |
| **Spread** | How wide they're panned across the stereo field. |

## Filter

Shapes brightness by removing frequencies.

| Control | What it does |
|---|---|
| **LP12 / LP24 / BP / HP** | Filter type: 12 dB low-pass (gentle), 24 dB low-pass (steeper/fatter), band-pass, high-pass. |
| **Cutoff** | The frequency where the filter starts working — the main "brightness" control. |
| **Reso** | Resonance: emphasises frequencies right at the cutoff. High values = squelchy/whistling. |
| **Env Amt** | How far the **Filter Env** sweeps the cutoff. It's **bipolar** — turn it left for a downward sweep, right for an upward sweep. |
| **Key Trk** | Makes cutoff follow the note pitch so high notes stay bright. |

### Filter Env (A / D / S / R)
A dedicated envelope that moves the cutoff over time: **Attack** (rise), **Decay** (fall to sustain), **Sustain** (held level), **Release** (fall after key-up). Needs **Env Amt** turned up to be heard.

## Amp / LFO

| Control | What it does |
|---|---|
| **Amp Env (A/D/S/R)** | Shapes loudness over time — short Attack = plucky, long Attack = pad swell, etc. |
| **Velocity** | How much your key velocity affects loudness (0 = organ-like even level; high = dynamic). |
| **LFO → PIT / CUT / AMP** | Route the LFO to modulate **pitch** (vibrato), **cutoff** (wobble), or **amp** (tremolo). |
| **LFO Rate / Amt** | Speed and depth of that modulation. |
| **POLY / MONO / LEG** | Voice mode: full polyphony, monophonic, or legato (mono without re-triggering the envelope on tied notes). |
| **Glide** | Portamento — slides pitch between notes (mono/legato). |
| **Drift** | Subtle random tuning instability for an analog, "alive" feel. |

## Synth Level

Output level of the synth engine in the overall mix.

### Try this
- **Fat saw lead:** both osc **SAW**, **O2 DET** ~12, **UNISON** on, **LP24**, Cutoff mid, a little **Env Amt** and short filter Decay.
- **Wobble bass:** **MONO**, **SUB** up, **LP24**, high **Reso**, LFO → **CUT**, Rate to taste.
- **Dream pad:** **TRI + SAW**, long Amp **Attack/Release**, low Cutoff with slow **Env**, add **Chorus** + big reverb in [[Effects]].
- Hear the filter: turn **Reso** up, **Env Amt** up, short **Filter Decay**, and hold a note — that's the classic synth "pew."
