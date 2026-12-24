# Effects

Redwing's effects are ordinary VST3 plugins: add them to a track like any other plugin. Each has a **POWER** switch. Together they make a guitar rig: put a gate, a drive, **Amp Sim**, **Cab Sim** and the time effects on one track.

![Amp Sim.](images/amp-sim.png)


## Tuner

A tuner with two modes, chosen with **MODE**: **Chromatic** shows the nearest note, **Guitar** shows the nearest string of the tuning picked with **TUNING** (Standard, Drop D, Drop C, Half Step Down, Open G, Open D, Open E, Open A, DADGAD). The guitar passes through, or is muted with **MUTE**.

![Tuner.](images/fx-tuner.png)

## Noise Gate

Silences the guitar between notes. The threshold is drawn on the signal graph so you can set it by eye.

![Noise Gate.](images/fx-noisegate.png)

| Control | Range | Default |
|---|---|---|
| **Threshold** | -90 to 0 dB | -60 dB |
| **Attack** | 0.1 to 50 ms | 1 ms |
| **Release** | 5 to 1000 ms | 100 ms |

## Denoiser

Removes background noise from a voice: hiss, fans, computer hum and room tone.

![Denoiser.](images/fx-denoiser.png)

| Control | Range | Default |
|---|---|---|
| **Amount** | 0 to 100 % | 70 % |
| **Mode** | AI or Classic | AI |

**AI** uses [RNNoise](https://gitlab.xiph.org/xiph/rnnoise), a neural network trained on speech and noise. **Classic** is a spectral gate that follows the noise floor by itself and works best on steady noise. The **Mode** button switches between them. More **Amount** is cleaner but can make the voice thin or watery; for singing 25 to 30 % is usually enough.

> [!WARNING]
> **Monitoring while you sing**
>
> The Denoiser adds a delay of about 30 ms in both modes. Redwing lines the track up automatically, but the delay is too long for monitoring yourself through it: switch it on after recording.

## Compressor

A compressor with two modes; the **Simple** and **Full** buttons in the header switch between them. Simple is a Dyna Comp style compressor with four knobs. Full has every control, linked stereo channels and a sidechain input. A new Compressor, and one from an older session, opens in Simple.

### Simple

**Sustain** lowers the threshold and raises the ratio together, with automatic makeup gain. **Blend** mixes in the dry sound for parallel compression.

![Compressor, Simple mode.](images/fx-compressor.png)

| Control | Range | Default |
|---|---|---|
| **Sustain** | 0 to 10 | 5 |
| **Attack** | 1 to 50 ms | 1 ms |
| **Level** | -12 to 12 dB | 0 dB |
| **Blend** | 0 to 100 % | 100 % |

### Full

The left graph is the curve: the output level against the input level. The right graph shows the last three seconds: the input, the output, and the reduction hanging from the top, with its largest value in dB.

![Compressor, Full mode.](images/fx-compressor-full.png)

| Control | Range | Default | What it does |
|---|---|---|---|
| **Threshold** | -60 to 0 dB | -24 dB | The level where compression starts. |
| **Ratio** | 1:1 to ∞:1 | 4:1 | How much of the level above the threshold is taken away. ∞:1 does not let it past the threshold once **Attack** has passed. |
| **Attack** | 0.1 to 200 ms | 5 ms | How fast the level goes down. |
| **Hold** | 0 to 500 ms | 20 ms | How long the reduction stays before the release. |
| **Release** | 10 to 2000 ms | 150 ms | How fast the level comes back. |
| **Knee** | 0 to 24 dB | 6 dB | How gradually compression sets in around the threshold. |
| **Range** | 0 to 60 dB | No limit | The most the level may go down. At 6 dB it never drops by more than 6 dB. |
| **Makeup** | -12 to 24 dB | 0 dB | Gain after the compression. |
| **Auto Makeup** | On/Off | Off | Sets the makeup from the threshold, ratio, knee and range. With **External** it is 0 dB. |
| **Auto Release** | On/Off | Off | Makes the release follow the signal: short peaks come back in about 30 ms, a reduction that has lasted a while (about 12 dB for 400 ms) in a second. **Release** is not used then. |
| **Mix** | 0 to 100 % | 100 % | How much of the compressed sound is mixed with the dry one. |
| **Stereo Link** | 0 to 100 % | 100 % | At 100 % both channels go down together and the stereo picture stays in place. At 0 % each works on its own. |
| **Detector** | Peak, RMS | Peak | Peak catches single hits, RMS follows the average loudness. |
| **Sidechain** | Internal, External | Internal | What the detector listens to: the track itself or the sidechain input. |
| **High-pass** | Off, 21 to 1000 Hz | Off | Takes the lows out of what the detector hears, so that they do not drive the compression. The sound itself is not filtered. |
| **Low-pass** | 1000 to 20000 Hz | Off | Takes the highs out of what the detector hears, together with **High-pass** it leaves a band. The sound itself is not filtered. |
| **Lookahead** | 0 to 10 ms | Off | Delays the sound by this much, so that the reduction can start before a peak arrives and the attack does not let its first part through. The plugin reports the delay to the host, which lines the other tracks up with it. Off: no delay. Simple has no lookahead. |
| **Listen** | On/Off | Off | Plays what the detector hears. |

> [!TIP]
> **To duck a bass under a kick**
>
> Put the Compressor on the bass track, switch it on and choose **Full** and **External**. On the kick track add a send to the **sidechain** input of the bass track. Lower **Threshold** until the bass goes down with every kick, set how deep with **Range** and how fast it comes back with **Release**.

## De-Esser

Tames harsh *s* and *sh* sounds by lowering a band around the chosen frequency, only while it is loud.

![De-Esser.](images/fx-deesser.png)

| Control | Range | Default |
|---|---|---|
| **Freq** | 3 to 10 kHz | 6.5 kHz |
| **Thresh** | -50 to 0 dB | -28 dB |
| **Range** | 0 to 20 dB (the most it reduces) | 6 dB |

Set **Freq** lower for male voices and higher for female ones.

## Leveler

Slowly raises quiet passages and lowers loud ones towards a target loudness, the way you would ride the fader by hand. It stands still in the pauses, and it does not change the character of single words the way a compressor does.

![Leveler.](images/fx-leveler.png)

| Control | Range | Default |
|---|---|---|
| **Amount** | 0 to 100 % (up to ±12 dB) | 50 % |

> [!TIP]
> **A voice chain**
>
> For speech or singing put these on one track, in this order: **High Pass**, **Denoiser**, **Noise Gate**, **De-Esser**, an EQ, **Leveler**, **Compressor**, **Saturator**, **Reverb** or **Delay**, **Limiter**.

## Vocal Rider

Rides the vocal fader for you: brings the voice to a target level, and no further than the range you allow. Below **Floor** (pauses, breaths) the fader stands still. **Leveler** does this with one knob; here you set each part yourself. The **RIDE** bar shows where the fader is now.

![Vocal Rider.](images/fx-vocalrider.png)

| Control | Range | Default |
|---|---|---|
| **Target** | -40 to -6 dB | -18 dB |
| **Above Music** | -12 to 12 dB | 0 dB |
| **Range** | 0 to 12 dB | 6 dB |
| **Speed** | 0 to 100 % | 50 % |
| **Floor** | -70 to -20 dB | -45 dB |
| **Output** | -12 to 12 dB | 0 dB |

**Follow music** holds the voice not at a fixed level but **Above Music** from the level of the music, so it rises with a loud chorus. Send the music without the voice to the **sidechain** input of the vocal track. With nothing on the sidechain, **Target** applies.

Put it before the compressor: the compressor then gets an even voice and works less.

## Overdrive

A TS808 style overdrive, with the clipping in the feedback loop.

![Overdrive.](images/fx-overdrive.png)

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

![Tube Amp.](images/fx-tubeamp.png)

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

![Cab Sim.](images/fx-cabsim.png)

| Control | Range | Default |
|---|---|---|
| **Level A** | -24 to 12 dB | 0 dB |
| **Level B** | -24 to 12 dB | 0 dB |

## Graphic EQ

A GE-7 style graphic EQ with seven octave bands from 100 Hz to 6.4 kHz and a **Level** control, with a live spectrum. Every band goes ±15 dB, and every band and the level are 0 dB by default.

![Graphic EQ.](images/fx-graphiceq.png)

| Band | Range |
|---|---|
| **100 Hz**, **200 Hz**, **400 Hz**, **800 Hz**, **1.6 kHz**, **3.2 kHz**, **6.4 kHz** | −15 to +15 dB |
| **Level** | −15 to +15 dB |

## High Pass, Low Pass and Band Pass

Three filters with a drawn response curve.

![High Pass.](images/fx-highpass.png)

![Band Pass.](images/fx-bandpass.png)

| Filter | Frequency range | Default |
|---|---|---|
| **High Pass** | 20 Hz to 2 kHz | 80 Hz |
| **Low Pass** | 500 Hz to 20 kHz | 6 kHz |
| **Band Pass** | 100 Hz to 5 kHz | 800 Hz |

**Resonance** goes from 0.5 to 10 (default 0.707, and 2 on the Band Pass). **Slope** on the High Pass and Low Pass is 6, 12, 18, 24, 36 or 48 dB per octave. They have sidechain ducking.

## Bit Crusher

A lo-fi effect that reduces the bit depth and the sample rate.

![Bit Crusher.](images/fx-bitcrusher.png)

| Control | Range | Default |
|---|---|---|
| **Drive** | 0 to 24 dB | 0 dB |
| **Bits** | 1 to 16 | 8 |
| **Rate** | 1000 to 48000 Hz | 12000 Hz |
| **Mix** | 0 to 100 % | 100 % |
| **Level** | -12 to 12 dB | 0 dB |

## Fuzz

A Big Muff style fuzz with two clipping stages (oversampled four times).

![Fuzz.](images/fx-fuzz.png)

| Control | Range | Default |
|---|---|---|
| **Fuzz** | 0 to 10 | 7 |
| **Tone** | 0 to 10 | 5 |
| **Level** | 0 to 10 | 5 |
| **Bias** | 0 to 10 | 5 |

## Saturator

Saturation that adds warmth and harmonic density, mixed in parallel. **Type** picks the character: **Tube** (asymmetric, warm), **Tape** (soft, duller as it is driven) or **Transistor** (clean until a hard edge). **Tone** tilts the saturated sound darker or brighter. The level stays matched as you turn **Drive**, so what you hear is the character, not the volume.

![Saturator.](images/fx-saturator.png)

| Control | Range | Default |
|---|---|---|
| **Type** | Tube, Tape, Transistor | Tube |
| **Drive** | 0 to 100 % | 25 % |
| **Tone** | -100 to 100 % | 0 % |
| **Mix** | 0 to 100 % | 50 % |
| **Output** | -12 to 12 dB | 0 dB |

## Parametric EQ

Four bands: a low shelf, two peaking bands and a high shelf, with a response curve.

![Parametric EQ.](images/fx-parametriceq.png)

| Band | Frequency range | Default | Q default |
|---|---|---|---|
| **Low** | 30 to 400 Hz | 100 Hz | 0.7 |
| **Low Mid** | 100 Hz to 2 kHz | 400 Hz | 1.0 |
| **High Mid** | 500 Hz to 8 kHz | 2 kHz | 1.0 |
| **High** | 2 to 16 kHz | 6 kHz | 0.7 |

Each band has **Gain** (−15 to +15 dB), **Freq** and **Q** (0.2 to 8). **Level** (−12 to +12 dB) sets the output.

## Mid-Side EQ

Splits a stereo sound into the **mid** (what both channels share: vocals, kick, bass) and the **side** (what sets them apart: the width of guitars, reverb, cymbals), equalises each on its own and puts them back together. Cut the lows of the side to keep the bass in the middle, lift the highs of the side to open a guitar wall, or dip the mid where the vocal needs room. A mono input has no side and comes out as the mid.

![Mid-Side EQ.](images/fx-midsideeq.png)

Each of the two paths, **Mid** and **Side**, has a low shelf, a peak and a high shelf, each with **Gain** (−15 to +15 dB) and **Freq**, the peak with **Q** (0.2 to 8) too, and a **Level** (−12 to +12 dB). **Side Level** at the bottom narrows the sound, at the top widens it. **Mono Below** (20 to 400 Hz, off at 20) takes everything under that frequency out of the side, so the bass stays in the middle; the side's own low shelf then works above it.

## Spectra EQ

A 24-band dynamic EQ on an interactive curve, with a spectrum behind it. Add bands on the curve, drag them, and choose their type.

![Spectra EQ.](images/fx-spectraeq.png)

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

![Chorus.](images/fx-chorus.png)

![Flanger.](images/fx-flanger.png)

| Control | Chorus | Flanger |
|---|---|---|
| **Rate** | 0.05 to 10 Hz (0.8 Hz) | 0.05 to 10 Hz (0.25 Hz) |
| **Depth** | 0 to 100 % (50 %) | 0 to 100 % (70 %) |
| **Delay** | 5 to 30 ms (12 ms) | 0.3 to 8 ms (2 ms) |
| **Feedback** | −90 to +90 % (0 %) | −90 to +90 % (50 %) |
| **Mix** | 0 to 100 % (50 %) | 0 to 100 % (50 %) |

## Doubler

A double of the take for vocals and guitars: two copies of the sound, one to each side, each a little late and with its timing wandering the way a second performance would. They sit under the original, which stays in the middle. Both copies are always late, so there is no latency.

![Doubler.](images/fx-doubler.png)

| Control | Range | Default |
|---|---|---|
| **Delay** | 10 to 60 ms | 25 ms |
| **Variation** | 0 to 100 % | 50 % |
| **Speed** | 0.1 to 3 Hz | 0.6 Hz |
| **Width** | 0 to 100 % | 100 % |
| **Mix** | 0 to 100 % | 50 % |

**Variation** is how far each copy's timing wanders, **Speed** how fast; at 0 the copies are plain echoes. **Width** 0 puts both copies in the middle.

## Phaser

Four to twelve all-pass stages.

![Phaser.](images/fx-phaser.png)

| Control | Range | Default |
|---|---|---|
| **Rate** | 0.05 to 5 Hz | 0.5 Hz |
| **Depth** | 0 to 100 % | 70 % |
| **Feedback** | -90 to 90 % | 50 % |
| **Stages** | 4, 6, 8, 12 | |
| **Mix** | 0 to 100 % | 100 % |

## Tremolo

Volume modulation with a sine, triangle or square wave.

![Tremolo.](images/fx-tremolo.png)

| Control | Range | Default |
|---|---|---|
| **Rate** | 0.5 to 30 Hz | 5 Hz |
| **Depth** | 0 to 100 % | 60 % |
| **Shape** | Sine, Triangle, Square | |

## Ring Mod

Multiplies the guitar with a carrier for metallic, bell-like sounds.

![Ring Mod.](images/fx-ringmod.png)

| Control | Range | Default |
|---|---|---|
| **Freq** | 20 to 5000 Hz | 300 Hz |
| **Wave** | Sine, Square, Saw | |
| **Mix** | 0 to 100 % | 100 % |
| **Level** | -12 to 12 dB | 0 dB |

## Auto-Wah

A resonant band-pass filter that follows your playing: the harder the pick attack, the further it moves, from **Bottom** towards **Top** (**Down** goes the other way). **Sensitivity** matches it to the level of your guitar.

![Auto-Wah.](images/fx-autowah.png)

| Control | Range | Default |
|---|---|---|
| **Sensitivity** | 0 to 100 % | 50 % |
| **Attack** | 1 to 100 ms | 10 ms |
| **Release** | 10 to 1000 ms | 150 ms |
| **Bottom** | 100 to 800 Hz | 300 Hz |
| **Top** | 800 to 5000 Hz | 2200 Hz |
| **Resonance** | 1 to 12 | 4 |
| **Direction** | Up, Down | Up |
| **Mix** | 0 to 100 % | 100 % |

## Clipper

Cuts the peaks off at a ceiling, instantly, with no attack or release. On a drum bus it takes the tips off the hits, so the drums get louder without the pumping of a limiter. **Softness** bends the curve in below the ceiling: at 0 % it is a hard clip, higher is rounder and starts earlier.

![Clipper.](images/fx-clipper.png)

| Control | Range | Default |
|---|---|---|
| **Drive** | 0 to 24 dB | 0 dB |
| **Ceiling** | -24 to 0 dB | -1 dB |
| **Softness** | 0 to 100 % | 25 % |
| **Output** | -12 to 12 dB | 0 dB |

The clipper runs at four times the sample rate to keep it clean. **CUT** shows how much comes off the peaks. **Match level** takes the drive back off the output, so you compare the sound and not the loudness.

## Limiter

A brick-wall limiter with a 1 ms lookahead.

![Limiter.](images/fx-limiter.png)

| Control | Range | Default |
|---|---|---|
| **Input** | 0 to 24 dB | 0 dB |
| **Ceiling** | -12 to 0 dB | -1 dB |
| **Release** | 10 to 1000 ms | 100 ms |

## Multiband Comp

Three bands, split with Linkwitz-Riley crossovers. Each band has its own **Threshold** (−60 to 0 dB, default −24), **Ratio** (1 to 20, default 4:1) and **Gain** (−12 to +12 dB).

![Multiband Comp.](images/fx-multiband.png)

| Control | Range | Default |
|---|---|---|
| **Low / Mid** crossover | 60 to 800 Hz | 200 Hz |
| **Mid / High** crossover | 800 Hz to 8 kHz | 2.5 kHz |
| **Attack** | 0.5 to 100 ms | 10 ms |
| **Release** | 20 to 1000 ms | 150 ms |
| **Output** | −12 to +12 dB | 0 dB |

## Harmonizer

Adds a copy of the guitar shifted in pitch (with a phase vocoder) and mixes it with the dry guitar.

![Harmonizer.](images/fx-harmonizer.png)

| Control | Range | Default |
|---|---|---|
| **Shift** | −12 to +12 semitones | +12 |
| **Level** | 0 to 100 % | 50 % |
| **Dry** | 0 to 100 % | 100 % |

## Delay

An analog-style delay: the **Tone** control darkens the repeats in the feedback loop. Changing **Time** while playing bends the pitch, like tape.

![Delay.](images/fx-delay.png)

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

![Reverb.](images/fx-reverb.png)

| Control | Range | Default |
|---|---|---|
| **Decay** | 0 to 10 | 5 |
| **Tone** | 0 to 10 | 5 |
| **Mix** | 0 to 10 | 3 |

## Shimmer

A reverb whose tail is shifted up an octave and fed back in, for glassy, rising pads.

![Shimmer.](images/fx-shimmer.png)

| Control | Range | Default |
|---|---|---|
| **Decay** | 0 to 10 | 6 |
| **Shimmer** | 0 to 10 | 5 |
| **Tone** | 0 to 10 | 6 |
| **Mix** | 0 to 10 | 4 |

## Pitch Correction

Pulls a sung note to the nearest note of the key. For **one voice at a time**: chords and several singers on one track are not corrected.

![Pitch Correction.](images/fx-pitchcorrection.png)

| Control | Range | Default |
|---|---|---|
| **Key** | C to B | C |
| **Scale** | Chromatic (every semitone), Major, Minor (natural) | Chromatic |
| **Speed** | 0 to 400 ms: how fast the pitch is pulled | 40 ms |
| **Amount** | 0 to 100 %: how far it is pulled | 100 % |
| **Voice** | Bass, Baritone, Tenor, Alto, Soprano: who is singing | Bass |

**Voice** sets the lowest note the plugin hears: the higher the voice, the shorter the delay. A note below that passes uncorrected.

| Voice | Lowest note heard | Delay |
|---|---|---|
| **Bass** | 75 Hz (about D2) | 29 ms |
| **Baritone** | 95 Hz (F#2) | 23 ms |
| **Tenor** | 125 Hz (B2) | 18 ms |
| **Alto** | 170 Hz (F3) | 13 ms |
| **Soprano** | 240 Hz (B3) | 9 ms |

The big readout shows the note the voice is pulled to and how far it was from it, in cents.

- For a natural result keep **Speed** at 40 to 150 ms: vibrato and slides between notes survive.
- **Speed** 0 gives the hard, robotic effect.
- If you know the key of the song, set it with **Major** or **Minor**: notes outside it are then never chosen.

It hears pitches up to 1000 Hz. Consonants, breaths and silence pass as they are. Redwing lines the delay up on playback. To monitor yourself through it while you sing, pick the highest **Voice** that still covers your lowest note and keep the sound card's buffer small.

## Utility

The small jobs on any track or bus.

![Utility.](images/fx-utility.png)

| Control | Range | Default |
|---|---|---|
| **Gain** | -24 to +24 dB | 0 dB |
| **Width** | 0 to 200 % (0 is mono, 100 leaves it as it is) | 100 % |
| **Balance** | -100 (left only) to 100 (right only) | 0 |
| **Mono** | on or off | off |
| **Invert L**, **Invert R** | flip the phase of one side | off |

The phase is inverted before the width and mono, so you can mend an out-of-phase recording and then fold it to mono.

## Imager

The stereo width of the lows, mids and highs, each on its own. 0 % is mono, 100 % leaves the band as it is, 200 % doubles the sides. A usual start: lows narrow, highs wider. The mono sum does not change at any width.

![Imager.](images/fx-imager.png)

| Control | Range | Default |
|---|---|---|
| **Low Width** | 0 to 200 % | 100 % |
| **Mid Width** | 0 to 200 % | 100 % |
| **High Width** | 0 to 200 % | 100 % |
| **Low / Mid** | 40 to 800 Hz | 150 Hz |
| **Mid / High** | 1000 to 12000 Hz | 4000 Hz |

**Solo** under a width knob plays that band alone, which helps to set the crossovers. A second click brings the others back.

**CORRELATION** near +1 is close to mono, 0 is very wide; below 0 much of the sound disappears when played in mono. On a mono recording the plugin has nothing to widen: use **Doubler** first.

## Meter

Shows how loud a track, a bus or the master is, without changing the sound.

![Meter.](images/fx-meter.png)

- **Momentary** (the last 400 ms), **Short term** (the last 3 s) and **Integrated** (everything since the last reset, pauses left out) loudness in LUFS, as in ITU-R BS.1770.
- **True peak** in dBTP: the highest peak since the last reset, including peaks between samples.
- **Spectrum**: the frequencies from 20 Hz to 20 kHz.

**Reset** starts the integrated loudness and the true peak again: press it, then play the part you want to measure. Put the Meter last in the chain to measure what comes out of it.

## Sidechain ducking

Some effects have a **ducking** section for use with a sidechain input (when the host provides one). While the sidechain signal is loud, the effect fades towards the dry sound.

| Control | Range | What it does |
|---|---|---|
| **Duck** | 0 to 100 % | How strongly the effect is taken away. 0 is off. |
| **Duck Threshold** | −60 to 0 dB | The sidechain level where ducking starts. |
| **Duck Attack** | 1 to 200 ms | How fast it ducks. |
| **Duck Release** | 10 to 1000 ms | How fast it comes back. |

The High Pass, Low Pass and Band Pass filters and the Graphic, Parametric and Spectra EQs have ducking.

The **Compressor** in Full mode has a sidechain input too: there the sidechain turns the sound down instead of fading an effect. See [Compressor](#compressor).

## Stereo

The EQs and the filters work in stereo. The dynamics plugins (gate, compressor, limiter, multiband compressor), the Denoiser, De-Esser, Leveler and Saturator process each channel. Utility and Meter work in stereo too. The other effects sum their input to mono and give a stereo result.

Amp models (`.nam`) and cabinet impulse responses are not included: put your own into `~/Documents/Redwing/AmpSim` and `~/Documents/Redwing/CabSim`. Subfolders become submenus.

---
[← Look and options](Look-and-options) · [Synth →](Synth)
