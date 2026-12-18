# First steps

## Starting a session

A project in Redwing is called a **session**. It is a folder holding `session.redwing` and a `Media` folder with every recording and imported file. Sessions are kept in `~/Music/Redwing` unless you save them elsewhere; once saved, a session is saved automatically while you work.

- **File → New session** (<kbd>Ctrl</kbd>+<kbd>N</kbd>) starts an empty one.
- **File → Open session** (<kbd>Ctrl</kbd>+<kbd>O</kbd>) opens a session, or a one-file package.
- **File → Open recent** lists the last ten saved sessions; click one to open it.
- A new session is not saved yet: it is kept in a temporary folder. **File → Save** (<kbd>Ctrl</kbd>+<kbd>S</kbd>) asks for a name the first time; closing it without saving asks whether to keep it.
- **File → Save as…** (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>S</kbd>) saves a copy under another name and goes on in the copy.
- **File → Save as one file (.redwingz)** packs the session and all its media into one file you can copy or send. Opening a `.redwingz` unpacks it into a new session folder.
- **File → Rename session…** gives the session a new name and moves its folder.
- **File → Restore from a backup** brings back an earlier saved state; Redwing keeps backups of the session as you save.

## Setting up your audio device

Open **File → Options** (<kbd>Ctrl</kbd>+<kbd>P</kbd>) and choose the **Audio and MIDI** page. Pick the audio device, sample rate and buffer size, and enable your MIDI inputs. A smaller buffer means less delay when you play through effects and more load on the computer. On Windows the device type list also offers ASIO® drivers, the best choice for low delay (ASIO is a registered trademark of Steinberg Media Technologies GmbH). The top right of the main window shows the sample rate, the buffer size, the CPU load, the input and output delay, and XRUN: the number of dropouts since the device was opened. If it grows while you play, raise the buffer size. Tracks that do not feed each other are processed on different processor cores.

**Safety fuse** (on the same page, on by default at +6 dB) protects your ears. A track that gets louder than the chosen level is muted at once, before the loud sound gets out; lower it and press **M** again. If the output as a whole gets past that level, everything goes silent until you press **Turn sound on**. Rendering to a file is not affected. The level is digital (dBFS): how loud it is in the room still depends on your volume knob.

The Options window has four pages:

| Page | What it holds |
|---|---|
| **Audio and MIDI** | Device, sample rate, buffer size, MIDI inputs. |
| **Plugins** | Plugin folders, scanning for VST3 plugins. |
| **Shortcuts** | Every keyboard shortcut, rebindable. |
| **General** | The folder for new sessions, the state of MP3 export, **Remote control (API)**, the language and the theme, and **Sessions**: how often a backup of the session is made and how many are kept, how soon after a change it is saved, how many undo steps are kept (more steps use more memory), and whether the last session opens at start. |

## Your first recording

1. Add a track with the **+** button, <kbd>Ctrl</kbd>+<kbd>T</kbd> or **Edit → New track**.
2. Press the round **R** button on the track to arm it. Right-click it to choose the input channel (or a stereo pair of inputs, or MIDI in).
3. Press the red **Record** button (<kbd>Ctrl</kbd>+<kbd>R</kbd>). Play or sing.
4. Press <kbd>Space</kbd> to stop (the cursor stays where you stopped) or <kbd>Enter</kbd> to stop and return the cursor to where the recording began. The recording lands on the track as a clip. Redwing moves it earlier by the input delay of your device, so it lines up with what you heard.

Turn on the **Metronome** (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd>) for a click. Right-click the metronome button to set a count-in of some bars before recording starts, the click sound, its volume and the accent on the first beat.

## Track templates

**Edit → New track from a template** adds the track (or tracks) saved earlier with **Save as a track template…** in a track header's menu. A template keeps the plugins with their settings, volume, pan, colour and the routing between the saved tracks: outputs to another track, sends, instrument outputs and folders. What pointed to a track that was not saved, and device outputs, go back to the master.

Three voice chains come with Redwing at the top of the same menu: **Voiceover**, **Podcast** and **Vocal**. Each adds a track with our plugins already set up (high pass, denoiser, de-esser, EQ, compressor, limiter and more); treat the settings as a starting point and set the gate and the compressor by ear.

## FX chains

A template always makes a new track. To put a set of plugins on a track you already have, or on the master, save it as a chain: open the **+ plugin** menu and choose **Save chain as...**. A chain keeps only the plugins, their order, settings and bypass. **Load chain** in the same menu adds them after the plugins already there; undo takes them off.

## Project branches

A branch is another version of the arrangement inside the same session: the tracks with their clips, MIDI, automation, plugins and fader settings, the markers and the tempo. The audio files are shared, so a branch costs almost no disk space. The master channel and the routing of the master stay as they are.

![The branch button after the time signature shows the branch you are in.](images/transport.png)

Click the button after the time signature on the transport bar. The first **New branch from here...** turns what you have into **Main** and makes a copy you can try things in. Choosing another branch in the list switches to it, also while the music plays: the master goes silent for a moment and comes back, so there is no click. Plugins that two branches share stay loaded, which keeps the switch quick.

**Take a track from...** copies one track from another branch into this one: everything, or only its clips and automation, its plugin chain, or its fader, pan, EQ, mute and solo. A track that you deleted here comes back whole. Taking a track is one undo step. Switching branches clears the undo history, as opening another session would, so finish what you are doing first. **Rename this branch...** and **Delete a branch** are in the same menu; the branch you are in cannot be deleted. The remote control has `branch.*` methods.

## Importing audio and MIDI

Drag audio files (wav, flac, mp3, ogg, aiff) or MIDI files onto the timeline, or use **File → Import audio or MIDI files**. A MIDI file creates a MIDI track with its notes.

---
[← Start](Home) · [The main window →](The-main-window)
