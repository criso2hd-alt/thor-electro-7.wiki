# Organ

<img src="https://raw.githubusercontent.com/criso2hd-alt/thor-electro-7/main/docs/wiki/panel-organ.png" width="240" align="right">

A modeled **tonewheel organ**. Each note is built by adding together up to nine sine "drawbars," then run through a scanner vibrato/chorus and a spinning **Leslie** rotary speaker — the classic gospel/jazz/rock organ sound.

## Drawbars

Nine sliders labelled by **footage**: `16′ 5⅓′ 8′ 4′ 2⅔′ 2′ 1⅗′ 1⅓′ 1′`. Lower footages are deeper/sub, higher footages are brighter harmonics. Drag or scroll each slider from **0 (off) to 8 (full)**. This is the heart of the tone — the whole character of the organ comes from the mix you draw here.

- `16′` = sub-octave body · `8′` = the fundamental (the note you press) · `4′`, `2′`, `1′` = octaves up · the fractional bars add sparkle and "quint" color.

## Vibrato / Chorus

Scanner modulation applied to the whole organ:

| Setting | Character |
|---|---|
| **OFF** | Dry, no movement. |
| **V1 / V2 / V3** | Vibrato — increasing depth (pitch movement). |
| **C1 / C2 / C3** | Chorus — richer, shimmering variants (V mixed with dry). |

## Percussion

A short, punchy tone added on the attack of the first note you hold — the signature organ "key click ping."

| Control | Options |
|---|---|
| **ON** | Enable percussion. |
| **2ND / 3RD** | Which harmonic the ping uses (third is brighter/hollower). |
| **FAST / SLOW** | How quickly the ping decays. |
| **SOFT / NORM** | Level of the ping. |

> Like the real thing, percussion only re-triggers after you fully release your hands — play legato and it fades; play detached and every note pings.

## Rotary Speaker (Leslie)

The rotating-horn cabinet that gives the organ its swirl.

| Control | What it does |
|---|---|
| **STOP / SLOW / FAST** | Cabinet speed. It **ramps** between speeds like a real motor spinning up or down — flip SLOW↔FAST mid-chord for the classic swell. |
| **Rotary Depth** | Amount of Doppler/amplitude swirl. |
| **Key Click** | Level of the mechanical attack/release click. |
| **Leak / Hum** | Tonewheel leakage and mains hum — adds vintage dirt and realism. |

## Organ Level

Output level of the organ engine in the overall mix.

### Try this
- **Jazz comp:** draw `8 8 8` on the first three bars, everything else off, Vibrato **C3**, Percussion off, Rotary **SLOW**.
- **Rock/gospel scream:** pull most bars up, Percussion **ON / 3RD / FAST**, Rotary **FAST**, and add a touch of **Drive** in [[Effects]].
- Ride the **STOP → SLOW → FAST** button during a held chord to hear the Leslie ramp — it's the single most "organ" move there is.
