# Effects

Redwing's effects are ordinary VST3 plugins: add them to a track like any other plugin. Each has a **POWER** switch. Together they make a guitar rig: put a gate, a drive, **Amp Sim**, **Cab Sim** and the time effects on one track.

![Amp Sim in the FX window.](images/amp-sim.png)


## Tuner

A tuner with two modes, chosen with **MODE**: **Chromatic** shows the nearest note, **Guitar** shows the nearest string of the tuning picked with **TUNING** (Standard, Drop D, Drop C, Half Step Down, Open G, Open D, Open E, Open A, DADGAD). The guitar passes through, or is muted with **MUTE**.

## Noise Gate

Silences the guitar between notes. The threshold is drawn on the signal graph so you can set it by eye.

| Control | Range | Default |
|---|---|---|
| **Threshold** | -90 to 0 dB | -60 dB |
| **Attack** | 0.1 to 50 ms | 1 ms |
| **Release** | 5 to 1000 ms | 100 ms |

## Compressor

A Dyna Comp style compressor. **Sustain** lowers the threshold and raises the ratio together, with automatic makeup gain. **Blend** mixes in the dry sound for parallel compression.

| Control | Range | Default |
|---|---|---|
| **Sustain** | 0 to 10 | 5 |
| **Attack** | 1 to 50 ms | 1 ms |
| **Level** | -12 to 12 dB | 0 dB |
| **Blend** | 0 to 100 % | 100 % |

## Overdrive

A TS808 style overdrive, with the clipping in the feedback loop.

| Control | Range | Default |
|---|---|---|
| **Drive** | 0 to 10 | 5 |
| **Tone** | 0 to 10 | 5 |
| **Level** | 0 to 10 | 5 |

## Amp Sim

Runs Neural Amp Modeler (NAM) captures of real amplifiers. **AMP MODEL** chooses the capture. **Input**, **Bass**, **Low Mid**, **High Mid** and **High** shape the sound before the model, **Presence** after it, and **Output** sets the level. Every `.nam` file in `~/Documents/Redwing/AmpSim` appears in the list (subfolders as submenus); any other file can be loaded with **Choose file…**.

| Control | Range | Default |
|---|---|---|
| **Input** | -20 to 20 dB | 0 dB |
| **Bass** | -12 to 12 dB | 0 dB |
| **Low Mid** | -12 to 12 dB | 0 dB |
| **High Mid** | -12 to 12 dB | 0 dB |
| **High** | -12 to 12 dB | 0 dB |
| **Presence** | -12 to 12 dB | 0 dB |
| **Output** | -40 to 12 dB | 0 dB |

## Tube Amp

A guitar amplifier built from its circuit, not from a recording: 12AX7 gain stages (one of them cold-biased, so it clips on one side first), the gain control with its bright capacitor, a treble/middle/bass tone stack, the master volume, and a push-pull power stage with an output transformer, a speaker load and negative feedback that sags under load. Every part is calculated sample by sample at four times the sample rate. It has no speaker, so put **Cab Sim** after it.

**Model** switches between four amps, each with the part values of a classic high-gain head (taken from published schematics; a few values that could not be read are the usual ones for that stage):

| Model | Character |
|---|---|
| **Brit Lead** | A 100 W British master-volume lead head: three stages, the cold clipper with an unbypassed 10k cathode, the 33k-slope tone stack. Reacts to how hard you play. |
| **Cascade** | A cascaded American lead head: four stages, 220k plate loads, a very cold 39k clipper, the slope resistor at 47k. The power stage stays clean, all the distortion is in the preamp. |
| **Rectified** | A three-channel rectifier head (the red channel): four stages, big attenuators and a 2 nF bright capacitor, a 680 pF Fender-style stack. Tight, high gain, the most sag. |
| **Euro Lead** | A German high-gain head (the lead channel): four stages with fully bypassed cathodes, a 220 nF bass capacitor and a 100k slope resistor in the stack, a linear treble pot. The most gain. |

**Gain** is the preamp volume: the higher it is, the earlier the stages clip, and at low settings the amp follows how hard you play. **Master** drives the power stage: low is clean headroom, high is power-amp saturation. **Presence** shunts the highs of the power stage's negative feedback, so the highs and the speaker's resonance come through more. **Input** is a trim for the level your interface delivers (a quiet signal makes the amp sound as if Gain was lower). Switching the model while playing restarts the circuit, so it clicks.

| Control | Range | Default |
|---|---|---|
| **Model** | Brit Lead, Cascade, Rectified, Euro Lead | Brit Lead |
| **Input** | -20 to 20 dB | 0 dB |
| **Gain** | 0 to 10 | 5 |
| **Bass** | 0 to 10 | 5 |
| **Middle** | 0 to 10 | 6 |
| **Treble** | 0 to 10 | 6 |
| **Presence** | 0 to 10 | 5 |
| **Master** | 0 to 10 | 5 |
| **Output** | -40 to 12 dB | 0 dB |

## Cab Sim

Plays up to two cabinet impulse responses at once, each with its own level. **CABINET IR** and **CABINET IR 2** choose the impulses; every WAV, AIFF or FLAC file in `~/Documents/Redwing/CabSim` is listed (subfolders as submenus), and **Choose file…** takes any other. Use two different cabinets or microphones and blend them with the levels.

| Control | Range | Default |
|---|---|---|
| **Level A** | -24 to 12 dB | 0 dB |
| **Level B** | -24 to 12 dB | 0 dB |

## Graphic EQ

A GE-7 style graphic EQ with seven octave bands from 100 Hz to 6.4 kHz and a **Level** control, with a live spectrum. Every band goes ±15 dB, and every band and the level are 0 dB by default.

| Band | Range |
|---|---|
| **100 Hz**, **200 Hz**, **400 Hz**, **800 Hz**, **1.6 kHz**, **3.2 kHz**, **6.4 kHz** | −15 to +15 dB |
| **Level** | −15 to +15 dB |

## High Pass, Low Pass and Band Pass

Three filters with a drawn response curve.

| Filter | Frequency range | Default |
|---|---|---|
| **High Pass** | 20 Hz to 2 kHz | 80 Hz |
| **Low Pass** | 500 Hz to 20 kHz | 6 kHz |
| **Band Pass** | 100 Hz to 5 kHz | 800 Hz |

**Resonance** goes from 0.5 to 10 (default 0.707, and 2 on the Band Pass). **Slope** on the High Pass and Low Pass is 6, 12, 18, 24, 36 or 48 dB per octave. They have sidechain ducking.

## Bit Crusher

A lo-fi effect that reduces the bit depth and the sample rate.

| Control | Range | Default |
|---|---|---|
| **Drive** | 0 to 24 dB | 0 dB |
| **Bits** | 1 to 16 | 8 |
| **Rate** | 1000 to 48000 Hz | 12000 Hz |
| **Mix** | 0 to 100 % | 100 % |
| **Level** | -12 to 12 dB | 0 dB |

## Fuzz

A Big Muff style fuzz with two clipping stages (oversampled four times).

| Control | Range | Default |
|---|---|---|
| **Fuzz** | 0 to 10 | 7 |
| **Tone** | 0 to 10 | 5 |
| **Level** | 0 to 10 | 5 |
| **Bias** | 0 to 10 | 5 |

## Parametric EQ

Four bands: a low shelf, two peaking bands and a high shelf, with a response curve.

| Band | Frequency range | Default | Q default |
|---|---|---|---|
| **Low** | 30 to 400 Hz | 100 Hz | 0.7 |
| **Low Mid** | 100 Hz to 2 kHz | 400 Hz | 1.0 |
| **High Mid** | 500 Hz to 8 kHz | 2 kHz | 1.0 |
| **High** | 2 to 16 kHz | 6 kHz | 0.7 |

Each band has **Gain** (−15 to +15 dB), **Freq** and **Q** (0.2 to 8). **Level** (−12 to +12 dB) sets the output.

## Spectra EQ

A 24-band dynamic EQ on an interactive curve, with a spectrum behind it. Add bands on the curve, drag them, and choose their type.

| Control (per band) | Range | What it does |
|---|---|---|
| **On** | | Switches the band on. |
| **Type** | Bell, Low Shelf, High Shelf, Low Cut, High Cut, Notch, Band Pass, Tilt Shelf | The shape of the band. |
| **Freq** | 20 Hz to 20 kHz | The centre or edge frequency. |
| **Gain** | −30 to +30 dB | How much it boosts or cuts. |
| **Q** | 0.1 to 30 | The width of the band. |
| **Slope** | 6, 12, 18, 24, 36, 48, 72, 96 dB/oct | The steepness of the cuts. |
| **Dynamic** | | Makes the band react to the level of the sound. |
| **Threshold** | −60 to 0 dB | The level where the dynamic action starts. |
| **Range** | 1 to 30 dB | How far the dynamics move the band's gain. |
| **Attack** | 1 to 500 ms | How fast it reacts. |
| **Release** | 10 to 2000 ms | How fast it lets go. |
| **Band Sidechain** | | The band listens to the sidechain input instead of the main signal. |

**Output** (−24 to +24 dB) sets the final level. The Spectra EQ also has sidechain ducking.

## Chorus and Flanger

A swaying delay line with a stereo wet signal. The Flanger has a short delay and feedback; the Chorus a longer delay and none by default.

| Control | Chorus | Flanger |
|---|---|---|
| **Rate** | 0.05 to 10 Hz (0.8 Hz) | 0.05 to 10 Hz (0.25 Hz) |
| **Depth** | 0 to 100 % (50 %) | 0 to 100 % (70 %) |
| **Delay** | 5 to 30 ms (12 ms) | 0.3 to 8 ms (2 ms) |
| **Feedback** | −90 to +90 % (0 %) | −90 to +90 % (50 %) |
| **Mix** | 0 to 100 % (50 %) | 0 to 100 % (50 %) |

## Phaser

Four to twelve all-pass stages.

| Control | Range | Default |
|---|---|---|
| **Rate** | 0.05 to 5 Hz | 0.5 Hz |
| **Depth** | 0 to 100 % | 70 % |
| **Feedback** | -90 to 90 % | 50 % |
| **Stages** | 4, 6, 8, 12 | |
| **Mix** | 0 to 100 % | 100 % |

## Tremolo

Volume modulation with a sine, triangle or square wave.

| Control | Range | Default |
|---|---|---|
| **Rate** | 0.5 to 30 Hz | 5 Hz |
| **Depth** | 0 to 100 % | 60 % |
| **Shape** | Sine, Triangle, Square | |

## Ring Mod

Multiplies the guitar with a carrier for metallic, bell-like sounds.

| Control | Range | Default |
|---|---|---|
| **Freq** | 20 to 5000 Hz | 300 Hz |
| **Wave** | Sine, Square, Saw | |
| **Mix** | 0 to 100 % | 100 % |
| **Level** | -12 to 12 dB | 0 dB |

## Limiter

A brick-wall limiter with a 1 ms lookahead.

| Control | Range | Default |
|---|---|---|
| **Input** | 0 to 24 dB | 0 dB |
| **Ceiling** | -12 to 0 dB | -1 dB |
| **Release** | 10 to 1000 ms | 100 ms |

## Multiband Comp

Three bands, split with Linkwitz-Riley crossovers. Each band has its own **Threshold** (−60 to 0 dB, default −24), **Ratio** (1 to 20, default 4:1) and **Gain** (−12 to +12 dB).

| Control | Range | Default |
|---|---|---|
| **Low / Mid** crossover | 60 to 800 Hz | 200 Hz |
| **Mid / High** crossover | 800 Hz to 8 kHz | 2.5 kHz |
| **Attack** | 0.5 to 100 ms | 10 ms |
| **Release** | 20 to 1000 ms | 150 ms |
| **Output** | −12 to +12 dB | 0 dB |

## Harmonizer

Adds a copy of the guitar shifted in pitch (with a phase vocoder) and mixes it with the dry guitar.

| Control | Range | Default |
|---|---|---|
| **Shift** | −12 to +12 semitones | +12 |
| **Level** | 0 to 100 % | 50 % |
| **Dry** | 0 to 100 % | 100 % |

## Delay

An analog-style delay: the **Tone** control darkens the repeats in the feedback loop. Changing **Time** while playing bends the pitch, like tape.

| Control | Range | Default |
|---|---|---|
| **Time** | 20 to 2000 ms | 400 ms |
| **Feedback** | 0 to 95 % | 35 % |
| **Tone** | 0 to 10 | 6 |
| **Mix** | 0 to 100 % | 35 % |
| **Ping-Pong** | Off / On | Off |
| **Sync** | Off / On | Off |
| **Note** | 1/1, 1/2, 1/2., 1/4, 1/4., 1/4T, 1/8, 1/8., 1/8T, 1/16, 1/16., 1/16T | 1/4. |

With **Sync** on, the time follows the tempo (the project tempo in Redwing) in the chosen note value. There is also a tap tempo.

## Reverb

A stereo reverb.

| Control | Range | Default |
|---|---|---|
| **Decay** | 0 to 10 | 5 |
| **Tone** | 0 to 10 | 5 |
| **Mix** | 0 to 10 | 3 |

## Shimmer

A reverb whose tail is shifted up an octave and fed back in, for glassy, rising pads.

| Control | Range | Default |
|---|---|---|
| **Decay** | 0 to 10 | 6 |
| **Shimmer** | 0 to 10 | 5 |
| **Tone** | 0 to 10 | 6 |
| **Mix** | 0 to 10 | 4 |

## Sidechain ducking

Some effects have a **ducking** section for use with a sidechain input (when the host provides one). While the sidechain signal is loud, the effect fades towards the dry sound.

| Control | Range | What it does |
|---|---|---|
| **Duck** | 0 to 100 % | How strongly the effect is taken away. 0 is off. |
| **Duck Threshold** | −60 to 0 dB | The sidechain level where ducking starts. |
| **Duck Attack** | 1 to 200 ms | How fast it ducks. |
| **Duck Release** | 10 to 1000 ms | How fast it comes back. |

The High Pass, Low Pass and Band Pass filters and the Graphic, Parametric and Spectra EQs have ducking.

## Stereo

The EQs and the filters work in stereo. The dynamics plugins (gate, compressor, limiter, multiband compressor) process each channel. The other effects sum their input to mono and give a stereo result.

Amp models (`.nam`) and cabinet impulse responses are not included: put your own into `~/Documents/Redwing/AmpSim` and `~/Documents/Redwing/CabSim`. Subfolders become submenus.

---
[← Look and options](Look-and-options) · [Synth →](Synth)
