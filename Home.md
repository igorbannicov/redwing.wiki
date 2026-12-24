# Redwing

*A multitrack recording studio with its own effects and instruments: audio, MIDI and VST3 plugins in one soft, uncluttered window.*

Version 0.16.0-beta

## Welcome to Redwing

Redwing is a multitrack recording studio. You record or import audio, play MIDI, mix everything on a mixer and use any VST3 plugin as an effect or an instrument. Its layout is flat and dense, in the spirit of Reaper, and its default keys follow Reaper's too, so they are easy to learn and all of them can be changed.

![The main window: the track list and timeline on top, the mixer below.](images/main.png)

### What you need

- A 64 bit Linux (built and tried on Ubuntu).
- An audio interface (or the built-in sound card) for recording and playback.
- Optional: a MIDI keyboard, and more VST3 plugins. Redwing brings its own instruments and effects.

### How this manual is organised

The first chapters take you from an empty project to a finished mix. Later chapters cover editing, takes, tempo, automation and the details of each window. Then come Redwing's own plugins: the effects, the Synth, Drums, Mastering and the smaller ones. The last chapters list every keyboard shortcut, the folders and the licences.

> [!TIP]
> **Learn by right-clicking**
>
> Almost everything in Redwing has a right-click menu: tracks, clips, takes, the ruler, markers, fades, plugin slots and automation lanes. If you wonder what you can do with something, right-click it.

## Installing

Redwing is built from its source and installed into your home folder:

```
cmake -S . -B build-ninja -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build-ninja --parallel
cmake --install build-ninja --prefix ~/.local
```

This installs the program, its menu entry and its plugins (into `~/.vst3/Redwing`, where other VST3 hosts find them too). Start it from the menu or with `redwing`. Sessions are kept in `~/Music/Redwing`, settings in `~/Redwing`. MP3 export needs the `ffmpeg` package.

## Chapters

- [First steps](First-steps)
- [The main window](The-main-window)
- [Editing clips](Editing-clips)
- [Takes and comping](Takes-and-comping)
- [Freeze, bounce and stacks](Freeze-bounce-and-stacks)
- [Tempo, grid and Smart Tempo](Tempo-grid-and-Smart-Tempo)
- [Markers and regions](Markers-and-regions)
- [The mixer](The-mixer)
- [Automation](Automation)
- [MIDI and the piano roll](MIDI-and-the-piano-roll)
- [Chords](Chords)
- [Rendering](Rendering)
- [Trouble Spot](Trouble-Spot)
- [Mix doctor and reference](Mix-doctor-and-reference)
- [Stems and audio to MIDI](Stems-and-audio-to-MIDI)
- [Pitch editor](Pitch-editor)
- [Remote control](Remote-control)
- [Look and options](Look-and-options)
- [Effects](Effects)
- [Synth](Synth)
- [Drums](Drums)
- [Bass, Guitar and Piano](Bass-Guitar-and-Piano)
- [Lo-Fi and Transient Shaper](Lo-Fi-and-Transient-Shaper)
- [Keyboard shortcuts](Keyboard-shortcuts)
- [Folders and files](Folders-and-files)
- [Troubleshooting](Troubleshooting)
- [Mastering](Mastering)
- [Licences](Licences)
