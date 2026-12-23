# The main window

From top to bottom the window has the menu, the **transport bar**, the **timeline** with its track headers, and a **bottom panel** that shows the mixer, the piano roll or the routing graph.

## Transport bar

Left to right: **New track**, go to start, stop, play, record, the position display (bars and beats, and minutes and seconds), the **tempo** and **time signature**, and toggle buttons for **loop**, **metronome**, **snap to grid** (with the **grid** list next to it) and **input monitoring**. At the right it shows the sample rate, the buffer size, CPU use and the device delay.

![The transport bar: play controls, the clock, tempo, time signature, the branch button and the grid.](images/transport.png)

**Play, pause and stop.** The **Play** button starts playback from the cursor and does nothing else. <kbd>Space</kbd> is pause: it stops where you pressed it, and pressing it again continues from there. <kbd>Enter</kbd> is stop: it stops and puts the cursor back where playback began, however you started it. <kbd>Ctrl</kbd>+<kbd>R</kbd> starts and stops recording. These keys work in plugin windows too, once you have clicked into a plugin of ours; in a text field they type as usual.

## Tracks and headers

Every track header shows the name, a volume slider with its value, a pan knob, **M** (mute), **S** (solo), the round **R** (arm for recording), a level meter, the **FX** button (the plugin chain) and **Env** (automation lanes). The track's number in the project (from 1, folders count) is drawn big and faint behind the controls, in the header and in the mixer strip. Drag the right edge of the header area to make it wider. Drag the **bottom edge** of a track to change its height; a taller track gets bigger controls. Double-click the edge to go back to the common height, and use <kbd>Ctrl</kbd> + wheel over the track list to change the common height. Over a header's volume or pan the mouse wheel scrolls the tracks as usual; hold <kbd>Ctrl</kbd> to change the value with the wheel (<kbd>Ctrl</kbd>+<kbd>Shift</kbd> for fine steps).

A very low track (under 40 pixels) keeps one row: the name, **M**, **S** and the volume; **R**, **FX** and the pan knob join them when the header is wide enough.

Below the last track, double-click to add a track, or right-click for the add menu (**New track**, **New drum kit**, **Import**, **Paste here**). Drag a header by the track name to reorder tracks.

**Choosing several tracks.** <kbd>Ctrl</kbd>+click on a header adds a track to the choice or takes it out, <kbd>Shift</kbd>+click chooses everything from the last chosen track to this one; a plain click chooses one track again. Chosen tracks have a frame. Then **M**, **S** and **R** of one of them switch all of them, the volume and pan sliders move all of them by the same amount, **Colour**, **Move into folder**, **Delete** and **Save as a track template…** in the right-click menu work on all of them (one undo step), and dragging a header moves them together, keeping their order.

Right-click a header for:

- **Rename**, **Colour**, **Plugins…**
- **Freeze track** and **Bounce in place** (see the chapter on freeze, bounce and stacks).
- **Save as a track template…** (the track, or all the chosen tracks, with their plugins and settings, volume, pan, colour and the routing between them, ready for any project).
- **Add track inside**, **Move into folder**, **Take out of folder** and **Make a summing stack**.
- **New track for an instrument output**, for a multi-output instrument (see Plugins and VST3).
- **Play an instrument output on this track**: this track, already there, receives one output of a multi-output instrument. Pick the ticked output again to take it away. A send from that instrument to this track is removed, because it would add the whole instrument on top.
- **Detect chords** and **Remove chords** (see Chords).
- **Duplicate track** (**Duplicate the chosen tracks** with several): copies the track with its clips, plugins, envelopes and routing right after it, named «… copy». On a folder it copies the tracks inside too. One undo step. Also **Track → Duplicate the selected tracks** (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd>).
- **Delete track** (can be undone). On a folder, **Delete track with the tracks inside** removes the whole folder.

A track that is **frozen** is tinted blue and marked FROZEN in its header.

## Panels

Four views share the bottom panel; switch with the buttons below it or the **View** menu:

- **Mixer**: a strip for every track and the master.
- **Piano roll**: the editor for the selected MIDI clip.
- **Routing**: the rack, where every route of the project is a cable.
- **Keyboard**: a MIDI keyboard played with the mouse. It plays, and records, the armed MIDI tracks; with none armed, it plays the selected track.

The other two icons there close the bottom panel and move its view into a window of its own (the panel hides); a drag on the top edge of the bottom panel changes its size. <kbd>Alt</kbd>+<kbd>M</kbd> shows or hides the mixer.

**Drag a window into the bottom panel** by its header: a detached view. Drop it on the open panel, or at the bottom edge of the main window where a closed one would open (the place lights up). Redwing remembers the layout.

When the mixer is too low for everything, its strips give up controls, the least used first: the plugin list folds into one **FX** button with their number (it opens the plugin chain), then output and sends go, then the dB value (it shows while you drag the fader), the pan knob and the plugin button. The name, the fader, the meter and **R**, **M**, **S** always stay.

**The status line.** Right of the panel buttons at the bottom of the window is a line of text. It shows the hint of the control under the mouse, and otherwise the latest message (a new one is highlighted for a few seconds, then stays dim). Click it for the list of the recent messages with their times.

## Zoom, scroll and follow

<kbd>Ctrl</kbd> + mouse wheel zooms in time. <kbd>+</kbd> and <kbd>-</kbd> zoom in and out, <kbd>F</kbd> zooms to fit the whole project. The wheel scrolls up and down, <kbd>Shift</kbd> + wheel (or a sideways wheel) scrolls in time, and the bar below the lanes does too. With **Follow the playhead** on, the view scrolls by itself while playing.

---
[← First steps](First-steps) · [Editing clips →](Editing-clips)
