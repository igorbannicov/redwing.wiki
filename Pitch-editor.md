# Pitch editor

For a recording of **one voice or one instrument at a time** (a vocal, a solo line, a bass), Redwing finds the notes and lets you edit each of them, like Melodyne. Double-click an audio clip, or right-click it and choose **Pitch editor (move single notes)...**. The bottom panel switches to the pitch editor (it has its own tab and a View menu entry, and can be detached into a window like the other panels). It shows a pitch grid; every note found is a block, and the thin line over them is the pitch as it was sung. The horizontal axis is the clip's own time. It works on one voice at a time: chords and noisy mixes are not read correctly.

![The pitch editor: notes as blocks on a pitch grid, edits shown with an outline where the note was.](images/pitch-editor.png)

**Select tool** (<kbd>V</kbd>)

- Click a note to select it, <kbd>Shift</kbd> or <kbd>Ctrl</kbd> adds to the selection, drag a rectangle over empty ground to select what it touches. <kbd>Ctrl</kbd>+<kbd>A</kbd> selects all, <kbd>Esc</kbd> clears. A click on empty ground puts the playhead there.
- **Drag a note up or down** to move its pitch; every selected note moves together. It lands on a note of the keyboard, hold <kbd>Alt</kbd> for a free move. The arrow keys move the selection by a semitone (<kbd>Shift</kbd>: an octave). The outline shows where the note was.
- **Double-click** a note: it is moved to the nearest note of the keyboard; double-click again to put it back (also brings a deleted note back).
- **Drag the left or right edge** of a note to change where it begins or ends. A neighbour that touches it follows.
- **Snap** moves the selected notes (all, when none is selected) toward the nearest note of the key. **Key** and **Strength** (second toolbar row) set what Snap and double-click pull toward: a tonic and a scale (chromatic, major, minor, major or minor pentatonic) and how far, from 0 to 100 %; rows outside the key are shaded and dragged notes land on notes of the key. With **Audition** on, clicking a note plays it.

**Split tool** (<kbd>S</kbd>) cuts the note under the pointer in two where you click. **Join** (<kbd>J</kbd>) makes the selected notes one. **Delete** (<kbd>Delete</kbd>) silences the selected notes (they stay as a dashed block; delete again to bring them back).

**Time tool** (<kbd>T</kbd>): drag a note to move it in time, or drag its edge to stretch it. The sound around the note is stretched to make room; this is done with stretch markers, so you can fine-tune them in the timeline afterwards.

**Sliders** work on the selected notes: **Vibrato** (100 % as sung, 0 % flat, 200 % twice as deep), **Tremolo** (the same for the loudness wobble), **Drift** (how much of the slow pitch drift inside a note is taken out), **Glide** (how long the note takes to slide into its pitch from the note before, so a moved note does not jump) and **Gain**. Double-click a slider to reset it. **Reset all** throws away every edit of the clip's notes.

Move the view with the mouse wheel (pitch), <kbd>Shift</kbd>+wheel (time), <kbd>Ctrl</kbd>+wheel (zoom time), <kbd>Alt</kbd>+wheel (zoom pitch), or drag with the middle button. Every edit is one undo step (<kbd>Ctrl</kbd>+<kbd>Z</kbd>). The result is rendered in the background, like stretching, and plays with the clip. Moved notes keep their length and their vowel (formants are preserved); very large moves sound less natural.

---
[← Stems and audio to MIDI](Stems-and-audio-to-MIDI) · [Remote control →](Remote-control)
