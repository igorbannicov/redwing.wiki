# Vocal Strip

Vocal Strip is a complete channel strip for speech and singing. It cleans the noise, tames the harshness, levels the loudness and finishes with polish and a safe limiter, all in one window. Pick a preset, adjust a few knobs and the recording sounds like it came out of a studio.

![Vocal Strip. The signal flows through the panels from the top left to the limiter at the end.](images/vocal-strip.png)

### Highlights

- **AI noise removal.** The denoiser is [RNNoise](https://gitlab.xiph.org/xiph/rnnoise), a neural network trained on speech noise. It removes hiss, fans and room hum while keeping the voice. If you prefer a classic approach, switch it to a spectral gate that follows the noise floor by itself.
- **The whole chain in one place.** Low cut, denoise, gate, de-esser, tone EQ, leveler, compressor, saturation, reverb, delay and a limiter. Every stage has its own switch.
- **Six presets that already work.** Default, Voiceover, Podcast and three vocal ones.
- **Even loudness.** The leveler slowly pulls the voice towards a target level, so you stop riding the fader.
- **Safe by design.** A lookahead limiter at the end; the delay caused by the denoiser is reported to the host, so tracks stay lined up.

Put it first on an audio track that carries a voice. It takes a mono signal and gives a stereo one.

> [!WARNING]
> **Monitoring while you sing**
>
> Vocal Strip adds a delay of about 30 ms. That is fine for mixing and for speech, but too much for monitoring yourself while singing through it. For tracking use the **Vocal: Tracking** preset, which switches the heavy stages off.

## A quick start

1. Open the **PRESET** list at the top left and choose the one closest to your material: **Voiceover** or **Podcast** for speech, one of the **Vocal** presets for singing.
2. Play the signal. Watch the **INPUT** knob: the voice should not clip, and the signal graph at the bottom (the blue IN line) should stay well below 0 dB on the loudest words.
3. Turn **DENOISE → AMOUNT** until the background noise is gone but the voice still sounds natural. If you hear a watery or choppy sound, lower it.
4. Adjust the **TONE EQ** to taste, and the compressor's **THRESH** until its bar moves a few decibels on the loud parts.
5. If the recording has long silences between phrases, switch the **GATE** on and set its threshold just above the noise.
6. Leave the **LIMITER** on at the end. It protects the next stage from peaks.

> [!TIP]
> **Every stage has a switch**
>
> The small switch in the corner of each panel turns that stage on or off, and the big **POWER** switch at the top right bypasses the whole plugin. Compare the processed and the original sound often.

## The Vocal Strip window

The top bar holds the **PRESET** list, the **IN** and **OUT** pickers and the **POWER** switch. Below it are the panels of the chain in the order the sound passes through them, and at the bottom a live graph of the signal.

### Working with the knobs

- **Drag** a knob up or down to change it. A bubble shows the value while you turn.
- Hold <kbd>Shift</kbd> while dragging for ten times finer control.
- Use the **mouse wheel** over a knob.
- **Click** a knob once to type an exact value; press <kbd>Return</kbd> to apply, <kbd>Esc</kbd> to cancel.
- **Double-click** a knob to return it to its default.
- A button with a name inside (like the denoiser's **AI**) steps through its choices when you click it.

### Meters

Some panels have a thin bar under their title:

| Panel | The bar shows |
|---|---|
| **Denoise** | How sure the neural network is that it hears a voice. |
| **Gate** | Lit while the gate is open. |
| **De-esser** | How much gain reduction it applies (up to 12 dB). |
| **Compressor** | How much gain reduction it applies (up to 20 dB). |

The **SIGNAL** graph at the bottom plots the level going in (blue) and coming out (orange) over time. While the gate is on, its threshold is drawn on it, which makes setting the gate easy.

### Input and output

Vocal Strip is mono in, stereo out. With a stereo input, the **IN** picker next to the presets chooses **In 1**, **In 2** or **In 1+2** (both summed, the default). The **OUT** picker sends the sound to **Stereo**, or the sum of both sides to **Left** or **Right** only, to feed one output of an interface. Presets never change these two pickers.

## The signal chain

The sound passes through these stages in this order:

**Input trim → Low Cut → Denoise → Gate → De-esser → Tone EQ → Leveler → Compressor → Saturation → Reverb and Delay → Limiter → Output**

### Input and Low Cut

**INPUT** (trim) sets the level that enters the chain, from −24 to +24 dB. Set it so the loudest parts are comfortable and not clipping.

**LOW CUT** is a steep 24 dB per octave high-pass filter from 20 to 400 Hz (default 80 Hz). It removes rumble, stand and desk noise and the thump of breaths and plosives. For a male speaking voice 80–100 Hz is typical; a higher voice can take more.

### Denoise

The denoiser works in two modes, chosen with the **MODE** button:

- **AI** uses RNNoise, a neural network trained on speech and noise. It is the best choice for hiss, fans, computer hum and room tone around a voice.
- **Classic** is a spectral gate that follows the noise floor by itself. It has no neural network and works best on steady noise.

**AMOUNT** (0–100 %, default 70 %) sets how much of the noise is removed. More is cleaner but can make the voice thin or watery; for singing, lower values (25–30 %) are usually enough. Both modes always run internally, so switching between them is instant and the delay stays the same.

### Gate

The gate lowers the sound between words and phrases. It is off by default.

| Knob | Range | What it does |
|---|---|---|
| **THRESH** | −80 to −20 dB | The level under which the gate closes. Set it above the noise and below the quietest words. |
| **RANGE** | −80 to 0 dB | How far it lowers the sound when closed. A moderate range (−25 to −30 dB) sounds more natural than a full mute. |
| **RELEASE** | 20 to 500 ms | How fast it lets go after a sound. |

### De-esser

The de-esser tames harsh *s* and *sh* sounds by lowering the gain in a band around the chosen frequency, only while they are loud.

| Knob | Range | What it does |
|---|---|---|
| **FREQ** | 3 to 10 kHz | The centre of the band it listens to (default 6.5 kHz). Lower for male voices, higher for female voices. |
| **THRESH** | −50 to 0 dB | The level above which it starts to work. |
| **RANGE** | 0 to 20 dB | The most it will reduce. |

### Tone EQ

Four broad bands, each ±12 dB:

| Band | Centre | Use it to |
|---|---|---|
| **BODY** | 120 Hz | Add warmth and weight, or remove boom. |
| **MUD** | 320 Hz | Clear a boxy, muddy sound with a cut. |
| **PRESENCE** | 3.2 kHz | Make the voice stand out and sound closer. |
| **AIR** | 10 kHz | Add openness and shine. |

### Leveler

The leveler slowly raises quiet passages and lowers loud ones towards a target loudness, the way you would ride the fader by hand. It works slowly, so it does not change the character of individual words the way a compressor does. **AMOUNT** goes from 0 to 100 % (default 50 %). It is off by default and on in the speech presets.

### Compressor

A soft-knee compressor that evens out the short-term dynamics.

| Knob | Range | What it does |
|---|---|---|
| **THRESH** | −50 to 0 dB | Above this level the sound is turned down. |
| **RATIO** | 1:1 to 20:1 | How strongly it turns it down. 2–4:1 is typical for voice. |
| **ATTACK** | 0.1 to 100 ms | How fast it reacts. A slower attack lets the start of words through. |
| **RELEASE** | 10 to 1000 ms | How fast it lets go. |
| **MAKEUP** | 0 to 24 dB | Brings the level back up after compression. |

Watch the bar under the title: a few decibels of reduction on loud words is a good start.

### Saturation

A parallel soft clipper that adds warmth and a little harmonic density. **DRIVE** (0–100 %) sets how hard the signal is pushed and **MIX** (0–100 %) blends it with the clean signal. Off by default.

### Reverb and Delay

**Reverb** has **SIZE**, **DAMP** (how fast the high frequencies fade), **PRE-DLY** (0–100 ms, a gap before the reverb starts, which keeps the voice clear) and **MIX**.

**Delay** is a ping-pong delay that bounces between the left and right sides. **TIME** goes from 20 ms to 1 s, **FEEDBACK** from 0 to 90 %, and **MIX** blends it in.

Both are off by default. Use small amounts: a mix of 8–12 % is already plenty.

### Limiter and Output

The **LIMITER** is the last safety net, with a lookahead of 1.5 ms. **CEILING** (−12 to 0 dB, default −1 dB) is the level the sound never exceeds. **OUTPUT** (−24 to +12 dB) sets the final level.

## Vocal Strip presets

The **PRESET** list at the top loads a complete setting. A preset sets every parameter of the chain, except the **IN** and **OUT** pickers. The project remembers your changes with the project.

| Preset | For | What it does |
|---|---|---|
| **Default** | A neutral start | The plain defaults: low cut, denoise, de-esser, tone EQ, compressor and limiter on. |
| **Voiceover** | Narration and audiobooks | Strong denoise (85 %), gate, a touch of presence and air, a leveler at 60 % and a moderate compressor. |
| **Podcast** | Speech for listening | Denoise 80 %, a gate, extra body and presence, a leveler, a firmer compressor and a little saturation. |
| **Vocal: Clean Pop** | Modern singing | Light denoise, a brighter de-esser, lifted air, light saturation, a short reverb and a quiet delay. |
| **Vocal: Warm** | Intimate, rounded vocals | Extra body, less mud, more saturation and a small reverb. |
| **Vocal: Tracking** | Recording a singer | Denoise, de-esser and EQ off, a gentle compressor and a safe limiter: the lightest chain, for recording. |

## Latency

- **Latency.** The denoiser needs about 30 ms (20 ms for the network and 10 ms of block padding). The same delay is used in both modes, the dry signal waits the same time, and the plugin reports it to the host, so Redwing lines the track up automatically. The limiter adds 1.5 ms more.

---
[← Drums](Drums) · [Bass, Guitar and Piano →](Bass-Guitar-and-Piano)
