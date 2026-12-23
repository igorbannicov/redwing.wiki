# Keyboard shortcuts

These are the defaults. Every one can be changed in **File → Options → Shortcuts**.

### Transport

| Action | Key |
|---|---|
| Play / stop | <kbd>Enter</kbd> |
| Play / pause | <kbd>Space</kbd> |
| Record | <kbd>Ctrl</kbd>+<kbd>R</kbd> |
| Repeat (loop) | <kbd>R</kbd> |
| Punch in/out | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> |
| Metronome | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd> |
| Insert a marker | <kbd>M</kbd> |
| Insert a region from the time selection | <kbd>Shift</kbd>+<kbd>R</kbd> |
| Next / previous marker | <kbd>Ctrl</kbd>+<kbd>→</kbd> / <kbd>Ctrl</kbd>+<kbd>←</kbd> |
| Go to start / end | <kbd>Home</kbd> / <kbd>End</kbd> |

### Edit

| Action | Key |
|---|---|
| Undo / redo | <kbd>Ctrl</kbd>+<kbd>Z</kbd> / <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd> or <kbd>Ctrl</kbd>+<kbd>Y</kbd> |
| Cut / copy / paste | <kbd>Ctrl</kbd>+<kbd>X</kbd> / <kbd>C</kbd> / <kbd>V</kbd> |
| Duplicate | <kbd>Ctrl</kbd>+<kbd>D</kbd> |
| Delete | <kbd>Delete</kbd> or <kbd>Backspace</kbd> |
| Split at the cursor | <kbd>S</kbd> |
| Glue / heal splits | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>G</kbd> / <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>H</kbd> |
| Select all | <kbd>Ctrl</kbd>+<kbd>A</kbd> |
| Item properties (rate, pitch) | <kbd>F2</kbd> |
| Cycle ripple editing | <kbd>Alt</kbd>+<kbd>P</kbd> |
| Add a stretch marker | <kbd>W</kbd> |
| Next / previous take | <kbd>T</kbd> / <kbd>Shift</kbd>+<kbd>T</kbd> |
| Normalize | <kbd>Shift</kbd>+<kbd>N</kbd> |
| Tempo / time signature change | <kbd>Shift</kbd>+<kbd>C</kbd> |

### Track, file and view

| Action | Key |
|---|---|
| New track | <kbd>Ctrl</kbd>+<kbd>T</kbd> |
| Remove the selected track | <kbd>Ctrl</kbd>+<kbd>Delete</kbd> |
| Duplicate the selected tracks | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd> |
| New / open / save session | <kbd>Ctrl</kbd>+<kbd>N</kbd> / <kbd>O</kbd> / <kbd>S</kbd> |
| Render the mix | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>R</kbd> |
| Options | <kbd>Ctrl</kbd>+<kbd>P</kbd> or <kbd>Ctrl</kbd>+<kbd>,</kbd> |
| Show / hide the mixer | <kbd>Alt</kbd>+<kbd>M</kbd> |
| Zoom in / out | <kbd>+</kbd> / <kbd>-</kbd> |
| Zoom to fit | <kbd>F</kbd> or <kbd>Ctrl</kbd>+<kbd>0</kbd> |

Commands without a default key (Smart Tempo, Auto stretch markers, Reverse as a new take, the markers list and others) can be given one in the Shortcuts page.

## MIDI controllers

A MIDI controller (knobs, faders, pads, a foot pedal) can drive Redwing. Enable the device on **File → Options → Audio and MIDI** first.

- **Any action.** Open **Options → Shortcuts**, select the action, press **MIDI learn** and move a knob or press a key or pad. The action now shows a second cap, for example *CC 64* or *Note 36*. A key or pad runs it when pressed; a knob or pedal runs it once each time it crosses the middle. **Remove MIDI** takes the binding away.
- **Faders, pan, mute and solo.** Right-click a mixer strip (its name or the empty space) and choose **MIDI learn: volume**, **pan**, **mute** or **solo**, then move the control. A knob sets the value (the fader runs from −∞ to +12 dB, pan from left to right); a key or pad toggles mute and solo. The master strip has volume.
- A control is tied to one thing: binding it again moves it. A binding made on one MIDI channel hears only that channel; learning from the controller ties it to the channel it sent on.
- The bindings are saved with the program settings, not with the session. The remote control has `midi.control.*` methods for them.

---
[← Lo-Fi and Transient Shaper](Lo-Fi-and-Transient-Shaper) · [Folders and files →](Folders-and-files)
