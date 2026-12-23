# Editing clips

## Selecting, moving and trimming

Click a clip to select it, <kbd>Shift</kbd>-click or <kbd>Ctrl</kbd>-click to add to the selection, <kbd>Ctrl</kbd>+<kbd>A</kbd> selects all. Drag a clip to move it in time or onto another track; several selected clips move up and down together. Drag its left or right edge to trim. Hold <kbd>Alt</kbd> while dragging to bypass the grid snap.

**Looping.** As in Reaper's *loop source*, drag the right edge of a clip out past what it holds and it repeats: an audio clip (without stretch markers or pitch change) plays its file again from the start, a MIDI clip repeats its notes and controllers every length it had when you first dragged its edge. A thin line marks where each repeat begins. In the piano roll the repeats are shown dimmed; edit the first one. Drawing a note after the pattern, or splitting the clip, turns the repeats into ordinary notes.

Dropping a clip below the last track puts it on a new track.

## Split, duplicate, copy, delete

| Action | Keys |
|---|---|
| Split at the playhead (or the time selection) | <kbd>S</kbd> |
| Duplicate | <kbd>Ctrl</kbd>+<kbd>D</kbd> |
| Copy / cut / paste at the playhead | <kbd>Ctrl</kbd>+<kbd>C</kbd> / <kbd>X</kbd> / <kbd>V</kbd> |
| Delete | <kbd>Delete</kbd> |
| Undo / redo | <kbd>Ctrl</kbd>+<kbd>Z</kbd> / <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd> |
| Normalize | <kbd>Shift</kbd>+<kbd>N</kbd> |

**Split at transients** (right-click an audio clip) cuts the selected audio clips just before each beginning of a sound: drum hits, plucked notes. Only clear beginnings count (a quarter of the strongest one), and none closer than 50 ms. With a time selection, only that part is cut. One undo step. Handy for moving a single hit, or for turning a drum loop into separate hits.

## Time selection and repeat

Drag on the ruler to make a **time selection**; a click on the ruler clears it. Split, auto stretch and tempo changes then work on that part only. The **Repeat** button (<kbd>R</kbd>) turns repeat on and off: it plays the time selection over and over, follows the selection when you change or clear it, and with no selection repeats the whole project.

## Glue and heal

**Glue** (<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>G</kbd>) renders the selected clips into one clip, keeping gain, fades and crossfades. MIDI clips are merged instead. **Heal splits** (<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>H</kbd>) joins neighbouring pieces of one recording again without rendering anything.

## Fades and crossfades

Every audio clip has round **fade handles** at its top corners; drag them to set the fade in and fade out. Right-click a fade to pick one of seven curve shapes or a low-pass fade, or to use the preset lengths of 3 ms, 50 ms, 250 ms or 1 s. Where two clips overlap on a track they **crossfade** automatically with equal power, and the crossfade is drawn as an X.

## Clip gain, rate and pitch

The right-click menu of a clip has **Clip gain** (−3 dB, +3 dB, reset) and **Normalize**. **Item properties** (<kbd>F2</kbd>) sets the playback **rate** (2 is twice as fast, 0.5 half speed; the clip becomes shorter or longer) and the **pitch** in semitones (the length stays).

## Ripple editing

With ripple on, deleting or shortening a clip pulls the later clips back. <kbd>Alt</kbd>+<kbd>P</kbd> cycles the mode: off, this track, all tracks. The current mode is shown in the Edit menu.

## Stretch markers

Select a clip and press <kbd>W</kbd> to add a stretch marker where the mouse (or playhead) is. Drag the marker's handle: the audio between markers is stretched or squeezed, and the pitch stays. **Auto stretch markers** (Edit menu) detects the beats of a clip and puts them on the grid; with a time selection it works only on that part. Right-click a clip to delete one marker or remove all of them.

---
[← The main window](The-main-window) · [Takes and comping →](Takes-and-comping)
