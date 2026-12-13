# Drums

Drums is a multi-mic drum sampler. It is made for what a guitarist needs at home: a believable kit, a groove that already sounds like a band, and a mixer you do not have to leave the plugin to use. Load a kit, drag a groove onto a track, record your guitar over it.

![The KIT page. Click any drum to play it.](images/drums-kit.png)

### What makes it sound real

- **A kit being played, not samples being triggered.** Every hit was recorded on all the microphones at once. Drums picks the hit by velocity with a little randomness and never plays the same one twice in a row, and the hi-hat chokes itself.
- **150 grooves in 9 styles**, with tom fills every 4 or 8 bars. Drag one onto a track as MIDI and write your riff around it.
- **A full mixer inside**: EQ, compressor, pan, mute, solo and polarity for every mic, a separate output for each, and a Glue bus compressor.
- **Build your own kit.** Replace any drum with one from another installed kit; the mixer and routing stay as they were.
- **Plays the MIDI you already have**, with drum maps for Superior Drummer 3, Steven Slate Drums 5 and MT Power Drum Kit 2.

The kits are large: the main one, CrocellKit, uses several gigabytes of memory (less at 16 bits, see *Settings*). A computer with 16 GB of memory is recommended.

## Getting kits

Kits are not part of Redwing because they are gigabytes in size. **MENU → Download kits…** fetches these free DrumGizmo kits into your kits folder; a stopped download goes on next time.

| Kit | Size | Notes |
|---|---|---|
| **CrocellKit** | 5.6 GB | A full, versatile rock kit with 27 instruments. |
| **DRSKit** | 2.8 GB | |
| **MuldjordKit** | 2.5 GB | |
| **The Aasimonster** | 2.4 GB | |

You can also unpack a kit there by hand: each kit goes in its own folder with its drumkit XML file, or its SFZ files. Drums reads the DrumGizmo kit format and SFZ kits (velocity layers, round robin, velocity gain). Some kits have "trigger" channels; they start muted.

## The Drums window

Drums has four pages, chosen with the buttons at the top: **KIT**, **MIXER**, **GROOVES** and **MAP**, plus **ABOUT** for the kit credits. The header also holds:

- **MENU**: *Settings…*, *Download kits…*, *Export .drumpack pack…*, *Open kits folder…* and *Window size…*.
- The **kit list**: every kit found in your kits folder. The line next to it shows what is loaded (for example "CrocellKit, 27 instruments, 6.18 GB").
- **SAVE**: saves what is playing as a kit of its own, with its swapped drums, mixer and feel. It then appears in the kit list under *My Kits*.

The window can be scaled from 60 % to 300 %: drag its corner, or use **MENU → Window size…**. Knobs behave the same everywhere: **drag** up or down, hold <kbd>Shift</kbd> for ten times finer control, use the **wheel**, **double-click** to reset, and click a knob to type its value.

## The KIT page

The KIT page shows the kit drawn as a real drum set. **Click a drum or cymbal to play it** (hold <kbd>Shift</kbd> to play it softly). Hits that arrive by MIDI light up the pieces, so you can see what is being played.

### The PIECE panel

Click a piece and the **PIECE** panel on the right shows its name and its articulations: for the snare they are *Hit*, *Rest*, *Rim* and *Rim Shot*, each with its MIDI note (38 D1, 39 D#1, 37 C#1, 40 E1). Click one to hear it.

The list at the top of the panel lets you **swap the drum**: choose another snare, tom, kick or cymbal from the same kit or from any other installed kit. Drums keeps the old drum's notes, microphones and peak level, so your mixer and your DAW routing do not change. The choice is saved with the session. A drum brought in from another kit brings only its close sound. Choose *As in the kit* to put the original back.

> [!TIP]
> **Build a kit from the best parts**
>
> Take the snare from one kit, the cymbals from another and keep the room sound of the first. When you like it, press **SAVE** to keep it as one of your own kits.

### The FEEL panel

| Knob | What it does |
|---|---|
| **VEL CURVE** | How hard playing translates into loudness (default 0.60). Lower values make soft notes louder. |
| **HUMAN VEL** | Random variation of the velocity, to avoid a mechanical feel. |
| **HUMAN TIME** | Random variation of the timing, in milliseconds. |
| **BLEED** | How loudly the microphones that are not aimed at the drum pick it up. 1.00 is the natural amount; 0 gives dry, isolated close mics. |
| **MASTER** | The output level (default −6 dB). |

## The MIXER page

![The MIXER page: a strip for every microphone and the output section at the right.](images/drums-mixer.png)

Every microphone of the kit has a channel strip, from the left: ambient and overhead mics, hi-hat, ride, snare top and bottom, toms, floors and the kick mics.

| Control | What it does |
|---|---|
| **LOW** | Low shelf at 100 Hz, ±12 dB. |
| **MID** | Bell at 800 Hz, ±12 dB. |
| **HIGH** | High shelf at 6 kHz, ±12 dB. |
| **COMP** | A one-knob compressor: it sets threshold and ratio together and adds makeup gain. |
| **PAN** | Position of the microphone in the stereo image. The defaults follow the drummer's point of view. |
| **Fader** | The level of the microphone, in dB. |
| **M / S / Ø** | Mute, solo and polarity (phase) invert. |
| **Output** | Where the channel goes: **Main**, or **Out 2** to **Out 9** for mixing in your project. |

On the right, the **OUT** section has the **MASTER** fader, **BLEED** and **GLUE**, a bus compressor that holds the whole kit together.

A new kit resets the mixer to its defaults. A saved session restores its mixer exactly.

### Using separate outputs

In Redwing, set the output of a mic channel to *Out 2* (or higher) and give the output its own track in Redwing (right-click the Drums track → **New track for an instrument output**). The channel then arrives on that track, ready for your own EQ, compression and effects. If an output is not enabled in the host, its channel plays on **Main** instead, so nothing goes silent. To use a track you already have, right-click it → **Play an instrument output on this track**.

## The GROOVES page

![The GROOVES page: styles and patterns on the left, the pattern grid on the right.](images/drums-grooves.png)

Drums has 150 built-in grooves in nine styles: **Rock**, **Metal**, **Metalcore**, **Punk**, **Industrial**, **Shuffle**, **Funk**, **Odd** (odd meters) and **Ballad**. Pick a style at the top left, then a groove from the list below it. The grid shows the pattern, one row per drum and one column per step. The light blue part is the **fill bar**, a tom run that replaces the last bar of a cycle, followed by a crash. Odd meters show their own bar length (for example 7/8).

### Playing a groove

- Press **PLAY** and the groove plays at the project tempo. While the transport runs it stays in sync with the bars; while it is stopped the groove keeps playing on its own, until you press **STOP** in Drums.
- The list next to PLAY chooses how often a fill is played (for example *Fill every 4 bars*).
- **HUMAN VEL** and **HUMAN TIME** work here too.

### Getting a groove onto a track

The area marked **DRAG MIDI TO DAW** holds one cycle of the groove as MIDI in the current drum map. Drag it onto a track, and the drums are now an ordinary MIDI clip that you can edit, copy and arrange. **SAVE MIDI…** writes the same cycle to a standard MIDI file instead.

## The MAP page

![The MAP page: every incoming note and the drum it plays.](images/drums-map.png)

A drum map tells Drums which incoming MIDI note plays which drum. This is how you play MIDI that was written for another drum plugin.

- The **Drum map** list at the top right chooses a ready-made map: **Drums / General MIDI** (the default), and maps that follow the published note maps of **MT Power Drum Kit 2**, **Steven Slate Drums 5** and **Superior Drummer 3**.
- Each row shows an incoming note on the left and the Drums drum it plays on the right. Change a row with its list, or press **X** to make the note silent.
- **Last note in** shows the last note Drums received. Play your controller or a track with MIDI, then press **+ ADD LAST NOTE** to make a row for it.
- Editing any row turns the map into **Custom**. It is saved with the session.

MIDI dragged out of the GROOVES page is written in the current map, so it also drives other plugins that use the same map.

## Settings and packs

Open **MENU → Settings…**:

- **Language**: English, Russian or Romanian.
- **Kits folder**: where Drums looks for kits (default `~/Documents/Redwing/DrumKits`).
- **Samples in memory**: 16 or 24 bits. 16 bits needs less memory; 24 bits keeps every detail of the recordings.

When you use several Drums plugins in one project, they share one copy of the kit in memory.

**Packs.**

**MENU → Export .drumpack pack…** writes the current kit, with its samples at 24 bits, its mics, swaps and mixer, into a single `.drumpack` file. It is one encrypted file, which is convenient to copy to another computer.

## Drum tips

- **Mixing in the plugin.** Start with the kit's own balance. Raise the overheads and ambient mics for space, the close mics for punch. Lower **BLEED** for a tighter, drier kit.
- **A tighter kick.** Mute the outside kick mic or lower its fader, and add a little **COMP** to the inside mic.
- **Louder or softer feel.** Use **VEL CURVE**: lowering it lifts the quiet hits, raising it makes the playing more dynamic.
- **Programming by hand.** Click the drums on the KIT page while your project records, or play a MIDI keyboard or pads.
- **Your own MIDI from other plugins.** Pick the right drum map first. If a drum plays the wrong piece, change that row.
- **Several outputs.** Send the kick and snare to their own outputs for parallel compression in your project.

---
[← Synth](Synth) · [Bass, Guitar and Piano →](Bass-Guitar-and-Piano)
