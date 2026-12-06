# Rendering

**File → Render mix to WAV or MP3** (<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>R</kbd>) writes the result to disk. You choose:

- the **part**: the whole project, the time selection or a region (a region can also be rendered from its own menu);
- the **format**: WAV at 16, 24 or 32 bit (float), or MP3;
- the **sample rate**: the device's, or any rate you pick;
- **stems**: one file per track instead of the mix.

A progress window appears; you can cancel it.

> [!NOTE]
> **MP3 needs ffmpeg**
>
> MP3 export uses ffmpeg, which is installed separately (on Ubuntu: `sudo apt install ffmpeg`). **Options → General** shows whether Redwing found it. WAV export works without it.

---
[← Chords](Chords) · [Mix doctor and reference →](Mix-doctor-and-reference)
