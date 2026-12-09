# Mastering

Mastering is the last plugin on the master: it shapes the tone, the dynamics and the width of the finished mix, and brings it to the loudness you want without going over the ceiling. Put it at the end of the master's plugin chain, after everything else.

The signal flows through the stages in this order: **Input trim → EQ → Multiband compressor → Imager → Limiter gain → Saturator → True-peak limiter → Dither**. Every stage has its own switch. The plugin is stereo in, stereo out.

## The Mastering window

The tabs along the top open one stage each:

- **EQ**: six bands. Band 1 is a low shelf and band 6 a high shelf; each can be turned into a cut (12 or 24 dB per octave). Bands 2 to 5 are bells. Each band has **Frequency**, **Gain** (−12 to +12 dB), **Q** and a **Placement**: the whole stereo signal, only the **Mid** or only the **Side**. Drag the dots on the spectrum; the wheel over a dot changes its **Q**.
- **MULTIBAND**: four bands with three crossovers. Each band has **Threshold**, **Ratio**, **Attack**, **Release** and **Gain**, with **Solo** and **Bypass** to listen to one band.
- **IMAGER**: the stereo width of three bands (low, mid, high), 0 to 200 %. 100 % leaves the width as it is; 0 % makes that band mono.
- **SATURATOR**: warm saturation with **Drive** (0 to 18 dB) and **Mix**, run at four times oversampling.
- **ASSISTANT**: see below.

The **limiter** section: **Gain** (0 to 24 dB) pushes the level into the limiter, **Ceiling** (−6 to 0 dBTP, default −1) is the true-peak level the sound never goes over, **Release** sets how fast it lets go, and **Dither** (off, 16 or 24 bit) is added last. **TRIM** sets the input level.

The meters show the loudness as in EBU R128 and ITU BS.1770: momentary, short-term and integrated LUFS, and the true peak. The spectrum behind the EQ shows the input.

## Listening and comparing

- **A** and **B** are two sets of settings; **A > B** copies one to the other. **UNDO** and **REDO** step through your changes.
- **BYPASS** plays the sound without the processing. **MATCH** lowers the processed sound to the loudness of the original, so a louder version does not fool you. **DELTA** plays only what the plugin changes (without the limiter's **Gain**).
- **LOAD...** and **REF**: load a finished song, then switch between it and your mix at the same loudness. A slider moves through the song.

These switches only change what you hear. They are skipped when Redwing renders a file.

## The assistant

**ASSISTANT** listens to a part of your mix (up to 20 seconds, as it plays) and sets the whole chain for you: the EQ against a target curve, the compression of each band, the width (a mono bass, wider highs), a mild saturation if it eases the limiter, and the limiter gain that reaches the loudness you picked. Choose a **Style** (**Balanced**, **Warm** or **Bright**) and a loudness target (**Streaming** −14 LUFS, **Loud** −11 LUFS or **Club** −8 LUFS), start it, then press play. **SOUND LIKE A TRACK...** does the same with a reference song: it matches that song's tone, dynamics, width and loudness instead. **REVERT** takes the result back.

Mastering adds a delay of a few milliseconds (the limiter's lookahead and the saturator), which it reports to Redwing, so the tracks stay lined up.

---
[← Troubleshooting](Troubleshooting) · [Licences →](Licences)
