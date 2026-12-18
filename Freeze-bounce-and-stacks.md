# Freeze, bounce and stacks

## Freeze

**Freeze track** renders the track as it sounds before its fader (clips and plugins) to a file. The track then plays that file and its plugins are bypassed, which saves CPU. A frozen track is tinted blue, marked FROZEN in its header and in the lane, and its clips cannot be edited until you unfreeze it (right-click the header → **Unfreeze track**). The clips and plugins are kept.

## Bounce in place

**Bounce in place** (right-click the track header) renders the track, with its plugins, before the fader, to a new audio track next to it. If you have a time selection it bounces that part; otherwise all the clips. The original track is muted, not deleted, so nothing is lost. MIDI tracks bounce to audio the same way.

## Folders and summing stacks

A **folder** is a track with other tracks inside it. The tracks inside play through the folder: its fader, plugins, mute and solo act on all of them, and you can fold it away. The chevron folds in two steps: first the tracks inside are shown at half height (name, volume, pan, FX), then they are hidden; and back the same way. Drag a track header onto another one to put it inside; drop it between two tracks to move it there.

![A folder: the tracks inside are indented and play through it.](images/folders.png)

**Make a summing stack with this track** creates a folder where the track is and puts the track in it. Drag more tracks onto it. This is the quick way to make a drum bus or a vocal group. **New drum kit** (Edit menu) creates a "Drums" folder with a track for every drum of a multitrack kit.

---
[← Takes and comping](Takes-and-comping) · [Tempo, grid and Smart Tempo →](Tempo-grid-and-Smart-Tempo)
