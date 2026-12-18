# MIDI and the piano roll

A MIDI track holds MIDI clips and an instrument plugin. Arm it and record from a connected keyboard, or double-click an empty place on a MIDI track to create a clip. **Double-click a MIDI clip** to open it in the piano roll.

![The piano roll in the bottom panel: notes on top, velocities below.](images/piano-roll.png)

In the piano roll:

- **Double-click** on an empty place to draw a note, **double-click on a note** to delete it, drag to move it, drag its edge to resize it. **Drag over an empty place** to select the notes inside the rectangle (hold <kbd>Shift</kbd> to add to the selection); the selected notes then move, resize and change velocity together.
- The **velocity lane** edits how hard each note is played.
- **Controller and pitch-bend lanes** draw and erase control changes.
- **Quantize** snaps notes to the grid.
- The **grid** list above the notes has triplets too (**1/4T**, **1/8T**, **1/16T**, **1/32T**, and **1/2T**): notes are drawn, snapped and quantized to them.
- Three **shape** buttons (rectangle, triangle, diamond) change how the selected notes are drawn, or how the next new notes will be: on a drum track they tell, say, an open hi-hat from a closed one. It is a look only (saved with the session), the sound does not change. The **velocity lane** is coloured by velocity, from blue (soft) through green and amber to red (hard).
- **2nd time signature** (next to **grid**, and also in the transport bar) lays a second time signature over the first, at the same tempo: 4/4 over 7/8, for instance. Its bar lines are drawn in teal (its beats lighter), counted from the start of the song or tempo change, so the two meters drift apart and meet again. It is a project setting, saved with the session, and works on the timeline too. While it is on, notes and clips snap to the nearest line of either grid, and **Quantize** does too.
- **Humanize** loosens the selected notes (all when none is selected): a random shift of each start (up to the **Timing** value, in ms, either way) and of each velocity (up to **Velocity**), then **Apply**. <kbd>Ctrl</kbd>+<kbd>Z</kbd> takes it back.
- MIDI clips lying on each other on one track play every note twice or more: the shared part is hatched in red with a **×N** badge, and in the piano roll a note written twice in the same place has a red outline and **×N**.
- <kbd>Ctrl</kbd>+<kbd>C</kbd>, <kbd>Ctrl</kbd>+<kbd>X</kbd> and <kbd>Ctrl</kbd>+<kbd>V</kbd> copy, cut and paste the selected notes, also into another clip. They are pasted at the playhead (at the left edge of the view when the playhead is outside the clip), on the grid.
- A keyboard on the left plays the track's instrument so you can hear what you draw.
- When the instrument names its notes (Drums does), the keyboard shows the names: kick, snare and so on.
- <kbd>Shift</kbd> + wheel (or a sideways wheel) and the bar at the bottom scroll in time, the wheel scrolls up and down, <kbd>Ctrl</kbd> + wheel zooms.

**Export to a .mid file** is in the right-click menu of a MIDI clip. Several clips are written as one track each, placed as in the project, with the tempo map.

---
[← Automation](Automation) · [Chords →](Chords)
