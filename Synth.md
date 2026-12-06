# Synth

Synth is a hybrid software synthesizer. It has a seven-voice supersaw, a wavetable oscillator, two filters, a modulation matrix you set up simply by dragging, a step arpeggiator and a trance gate. Add it to a MIDI track, arm the track and play.

![The SYNTH page: two oscillators, two filters, the envelope, the voice and master sections.](images/synth.png)

### Highlights

- **133 factory presets**, including 23 Industrial and 45 Metal, Metalcore and Punk: leads, pads, basses, keys, plucks and effects. Open the preset browser and find a sound in a minute.
- **Sound you move with your hands.** Take a source (an LFO, an envelope, velocity, a macro) and drag it onto a knob. A ring of the source's colour appears around the knob and shows the depth.
- **Wavetables without compromise.** 29 ready tables; your own WAV files in the Serum / Vital format are just dragged into the window. Every frame is prepared for each octave, so high notes do not alias.
- **An arpeggiator for unusual meters.** 16 steps, each with rest, accent, tie and transposition: 7/8 and 13/16 take a minute to program.
- **Modern features.** MPE, Scala microtuning, up to 32 voices, a High quality mode with oversampling, undo and redo, A/B comparison and MIDI learn on every knob.
- **You can see what happens.** The shape of the oscillators, the envelopes, the moving LFOs, an oscilloscope and a spectrum.

## Working the window

The window has four pages, chosen at the top left: **SYNTH** (the sound source), **MOD** (modulation), **ARP** (arpeggiator and gate) and **FX** (effects). The strip at the top has:

- the **preset bar**: arrows to step through presets, the name (click it to open the browser) and **Save**;
- **Undo** and **Redo**;
- the **A** and **B** slots, and **A → B** to copy the current sound to the other slot, so you can compare two variants;
- the **Tempo** (used when there is no host tempo).

At the bottom there is the **mod source strip** and a **keyboard**.

**Knobs:**

- **Drag** a knob up or down to change it, or use the **wheel**.
- Hold <kbd>Shift</kbd> for ten times finer control.
- **Click a knob** (or the value under it) to type an exact value.
- **Double-click** to reset the knob to its default.
- **Right-click** a knob for **MIDI learn**: choose it, then move a knob on your controller. The learned controller number is shown in the label.
- Window size: drag the window corner, from 70 % to 300 %.

Steps and arrow boxes (like *Octave*, *Semi*, *Unison*) change by clicking their left or right half, dragging, or using the wheel. Everything changes smoothly, with no clicks, also under automation.

## Presets

133 factory presets: **Industrial** (23), **Metal** (15), **Metalcore** (15), **Punk** (15), **Lead** (13), **Pad** (12), **Bass** (12), **Keys** (10), **Pluck** (9), **FX** (8) and **Init**.

![The preset browser: search, categories and favourites.](images/synth-browser.png)

Click the preset name to open the **browser**. Type in the search field to find a preset by name or category, mark favourites with the star and show only them with **Favourites**. Click a preset to load it; **Close** returns to the page you were on.

**Save** stores your own preset. Choose a name and a category; it is written to `~/Documents/Redwing/Synth/Presets/<Category>/` and appears in the browser. A preset remembers every knob, the modulation, the arpeggiator and the effects (but not the tempo, MPE or tuning, which belong to the project).

> [!TIP]
> **Compare with A/B**
>
> Make a change you are not sure about, copy the sound with **A → B**, keep tweaking in B, and switch between A and B while a chord is held to hear which one is better.

## The SYNTH page

### Oscillators

There are two oscillators. Each can be a **saw**, **square**, **triangle** or **sine** wave (PolyBLEP, with no aliasing) or a **wavetable**.

| Control | What it does |
|---|---|
| **Octave**, **Semi** | The pitch of the oscillator in octaves and semitones. |
| **Unison** | Up to 7 voices per oscillator, played together and slightly detuned. |
| **Detune** | How far the unison voices are spread apart. |
| **Level** | The level of the oscillator. |
| **Position** | For wavetables: where in the table the oscillator plays. Also works as a plain control for the other shapes. |
| **Table** | Chooses the wavetable (see below). |
| **Free / Sync** (osc 2) | **Sync** hard-syncs oscillator 2 to oscillator 1, with the jump smoothed to reduce aliasing. |
| **FM** (osc 2) | Phase modulation of oscillator 2 by oscillator 1. |

The display next to each oscillator shows its waveform, or the current frame of the wavetable.

### Sub and noise

**Sub** is a sine wave one octave below, and **Noise** is white noise. Both are mixed in with their own level.

### Wavetables

Seven tables are built into the program (Classic, Pulse, Sync, Vocal, Fold, Drawbar, Steps). Twenty-two more are factory tables made from single-cycle waves of the [AKWF](https://github.com/KristofferKarlAxelEkstrand/AKWF-FREE) collection (CC0): Bowed, Choir, FM Spectra, Tonewheel, Tines, Pickup, Low Wire, Chip, Overdrive, Reeds and others.

The **Position** knob moves smoothly through the frames of the table. Each frame is prepared for every octave, so high notes do not alias. The big display shows the frames stacked in depth with the current one highlighted; you can also drag the position with the mouse right on the display.

**Your own tables.** Use WAV files in the Serum / Vital layout (frames of 2048 samples). Put them in `~/Documents/Redwing/Synth/Wavetables/` and they appear in the list, or choose **Load file…** to open any WAV, or simply drag a WAV from your file manager onto the **Table** list. Presets and projects remember the file.

### Filters

**Filter 1** has the types **LP**, **HP**, **BP** (12 dB per octave), **LP24** (a 24 dB ladder), **HP24** and **Notch**, with **Cutoff**, **Resonance**, **Env** (how much the filter envelope opens the cutoff) and **Drive** before the filter. **Filter 2** has the same types plus **Off**, with its own cutoff and resonance, and works **Serial** (after filter 1) or **Parallel** (next to it). The orange ring around the cutoff shows the envelope's amount.

### Envelope

One ADSR section with three tabs: **AMP** (the volume), **FILTER** and **MOD** (a spare envelope for the mod matrix). **Attack**, **Decay**, **Sustain** and **Release** are the usual four; **Curve** bends the segments from straight lines to an exponential shape (a fast attack and a long tail). The display on the right draws the envelope.

### Voice

- **Poly**, **Mono** and **Leg** (legato) play modes; **Glide** slides between notes.
- **Bend Range** sets the pitch bend wheel range, 0–24 semitones.
- **Voices** sets the polyphony, up to 32. A stolen voice does not cut off: it glides to the new note.

### Master

- **Velocity** controls how much the key velocity affects the sound.
- **Width** sets the stereo width, **Volume** the output level.
- **Normal / High** quality: High runs the voices at twice the sample rate, with less aliasing from FM, sync and resonance, for about twice the CPU load.
- **MPE** (lower zone): every note has its own pitch bend (48 semitones), pressure and timbre (CC 74, a source in the matrix).
- **Tuning**: 12-TET or a Scala scale. Put `.scl` files (with a `.kbm` of the same name, if you have one) in `~/Documents/Redwing/Synth/Tunings/`. MPE and tuning belong to the project, not to presets.

## The MOD page

![The MOD page: two LFOs, four macros and the 8-slot matrix.](images/synth-mod.png)

### LFOs

There are two LFOs with the shapes sine, triangle, saw, square and sample-and-hold.

| Control | What it does |
|---|---|
| **Rate** | The speed in hertz, or in note values when synced. |
| **Amount** (LFO 1) | A direct amount to the **Cutoff** or the **Pitch**, chosen with the buttons under the shapes. LFO 2 works through the matrix only. |
| **Phase** | Where in its cycle the LFO starts. |
| **Delay** | The LFO fades in this long after the note starts. |
| **Free / Sync** | Sync follows the host tempo, with note values from 4 bars to 1/32, including dotted and triplets. |
| **Retrig / Free** | **Retrig** restarts the cycle on every note; **Free** runs one cycle for all voices (on the beat when synced). |

### Macros

Four **macro** knobs are sources for the matrix: one knob can move several parameters at once.

### Modulation by dragging

The strip above the keyboard lists the **mod sources**: LFO 1, LFO 2, Filter Env, Amp Env, Velocity, Wheel, Pressure, Key, Random, Macro 1–4, Mod Env and Timbre. **Drag a source with the mouse onto any knob.** A ring in the colour of the source appears around the knob and shows the depth and direction; a small dot next to it lets you drag up or down to change the depth, and a double-click removes the connection.

### The mod matrix

The same connections are listed in the **mod matrix**: eight slots, each with a source, a target and an amount slider from −1 to +1. Sources include aftertouch, the pitch of the note and a random number per note. Targets include pitch, levels, wavetable position, detune, FM, sub, noise, cutoff and resonance of both filters, drive, volume, pan and LFO speed.

> [!NOTE]
> **A fast way to learn**
>
> Load a preset you like and look at the matrix on this page: it shows exactly how the sound moves.

## The ARP page

![The ARP page: arpeggiator, step grid and the trance gate.](images/synth-arp.png)

### Arpeggiator

Switch the arpeggiator **On** and hold a chord. The direction can be **Up**, **Down**, **U/D** (up and down) or **Rnd**; **Octaves** extends the pattern over 1 to 3 octaves; **Rate** sets the note value, locked to the host tempo; **Length** sets how long each note sounds. **Latch** keeps playing after you let go of the keys, and a new chord replaces the old one.

### Step grid

The 16 **steps** are the pattern. Click a step to cycle it through **rest**, **note**, **accent** and **tie** (a tie joins it to the previous step). The number below each step is its **transposition** in semitones, from −12 to +12. **Steps** sets the pattern length, from 1 to 16, so odd meters like 7/8 or 13/16 are easy to program.

### Trance gate

The **gate** chops the sound rhythmically. Choose a **Pattern** (**Straight**, **Gallop**, **Offbeat**, **3-3-2**, **Stutter**) and a **Rate**; **Depth** sets how deeply the gate closes (0 is off).

The **output level** graph below shows the last three seconds of the output, so you can see how the arpeggiator, gate and envelopes shape the sound.

## The FX page

![The FX page: the effects chain, an oscilloscope and a spectrum.](images/synth-fx.png)

The effects run in this order: **DIST → GATE → MOD FX → DELAY → REVERB → EQ → COMP → LIMITER**.

| Effect | What it does |
|---|---|
| **DIST** | **Off**, **Drive**, **Clip** (with 4× oversampling) or **Crush**. **Amount** and **Tone**. |
| **MOD FX** | **Chorus**, **Flanger** or **Phaser** with **Rate**, **Depth** and **Mix**. |
| **LIMITER** | A safety limiter on the output, **On** by default. |
| **DELAY** | **Sync** (note values from the host tempo) or **Time** (milliseconds). **Feedback**, **Tone** (darkens the repeats), the amount (**Delay**), and **Stereo** or **Ping-Pong**. Changing the time slides, like a tape delay. |
| **REVERB** | A reverb on a feedback delay network: **Pre-Delay**, **Size**, **Decay**, **Damping**, **Width** and the amount (**Reverb**). |
| **EQ** | Three bands: **Low**, a **Mid** band with its **Mid Freq**, and **High**. |
| **COMPRESSOR** | **Off/On**, **Threshold**, **Ratio**, **Attack**, **Release** and **Gain**. |

The **oscilloscope** and **spectrum** at the bottom show the output as you play.

## Sound tips

- **Fat leads.** Use unison 7 on oscillator 1 with a moderate detune, a second oscillator one octave down, and a little **Sub**.
- **Movement on a pad.** Drag LFO 2 (slow) onto the wavetable **Position** and the **Cutoff**, and keep its **Delay** long so the movement arrives after the chord starts.
- **Expression.** Drag **Wheel** or **Pressure** onto the cutoff for performance control; **Velocity** onto the volume for dynamics.
- **Rhythm.** Turn the arpeggiator on, set **Latch**, and change **Steps** to 7 or 13 for an odd meter.
- **Save CPU.** Lower **Voices**, keep **Quality** on Normal, and use fewer unison voices.

---
[← Effects](Effects) · [Drums →](Drums)
