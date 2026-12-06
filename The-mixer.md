# The mixer

![The mixer: a strip per track and the master on the right.](images/mixer.png)

Each track has a strip: a **+ plugin** slot list, a pan knob, an output selector (**Master**, another track, or a pair of hardware outputs), **Sends**, the fader with its level meter and the **R**, **M**, **S** buttons. The **Master** strip is at the right. Plugins in a strip can be bypassed and dragged to another place or another track.

## Plugins and VST3

Click **+ plugin** (or the **FX** button on a track header) to add an effect or an instrument. Open **File → Options → Plugins** and scan the folders first; Redwing finds the VST3 plugins in the standard folders and in the ones you add. The FX window shows the track's chain on the left and the editor of the picked plugin on the right; **double-click a plugin name** to open its editor in a window of its own. The plugin state is saved with the session.

**Dragging plugins.** Drag a row of the FX window or a slot in the mixer onto another track or another place in a chain. Dragging a track's **FX** button carries the whole chain. Hold <kbd>Ctrl</kbd> to copy instead of moving. Undo and redo work.

**On and off.** Bypass in Redwing and the **POWER** switch of Redwing's own plugins are one switch: green when on, red when off. A plugin that fails to load is marked and does not stop the project.

For an instrument with several outputs (such as Drums), right-click its track → **New track for an instrument output**: one MIDI track plays the instrument, and every output gets a track with its own fader and plugins.

## Routing and sends

A track's output goes to the master by default; choose another track to make a **bus** or a **group**. A **send** copies the sound of a track (before or after the fader) to another track with its own level. The **Routing** panel draws this as a graph of boxes and wires. Drag from the output or send port of a box to another box to connect them, drag the boxes to arrange them, pan with the middle button and zoom with the wheel. Click a wire to select it, right-click it for its menu (edit or remove a send, send it back to the master), or cut several wires at once with a right-button drag across them.

---
[← Markers and regions](Markers-and-regions) · [Automation →](Automation)
