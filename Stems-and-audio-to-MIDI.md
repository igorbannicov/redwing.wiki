# Stems and audio to MIDI

Right-click an audio clip:

- **Separate stems: drums, bass, vocals, other** splits the recording into four parts. **Separate stems: 6, with guitar and piano** gives six. The parts appear as new tracks inside a folder named after the clip.
- **Audio to MIDI** writes the notes of the clip to a new MIDI track.

Both run on your own computer; none of your audio is sent anywhere. Long files take a while.

> [!NOTE]
> **The stem model is downloaded**
>
> The stem model is not part of Redwing. The first time you separate stems, Redwing downloads it once (110 or 170 MB, into `Documents/Redwing/Models`) and checks it. This needs the `curl` program, which Windows 10 and later include and Ubuntu has as a package. The weights of this model come from Meta's Demucs, whose licence for them is not clear, so use stem separation for non-commercial work only.

---
[← Mix doctor and reference](Mix-doctor-and-reference) · [Remote control →](Remote-control)
