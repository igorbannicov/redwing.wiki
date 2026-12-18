# The mixer

![The mixer: a strip per track and the master on the right.](images/mixer.png)

Each track has a strip: a **+ plugin** slot list, a pan knob, an output selector (**Master**, another track, or a pair of hardware outputs), **Sends**, the fader with its level meter and the **R**, **M**, **S** buttons. The **Master** strip is at the right. Plugins in a strip can be bypassed and dragged to another place or another track.

## Plugins and VST3

Click **+ plugin** (or the **FX** button on a track header) to add an effect or an instrument. The menu is in groups: instruments, our effects by what they do (guitar, dynamics, EQ and so on), other makers' effects by the maker. Open **File → Options → Plugins** and scan the folders first; Redwing finds the VST3 plugins in the standard folders and in the ones you add. The FX window shows the track's chain on the left and the editor of the picked plugin on the right; **double-click a plugin name** to open its editor in a window of its own. The plugin state is saved with the session.

**Dragging plugins.** Drag a row of the FX window or a slot in the mixer onto another track or another place in a chain. Dragging a track's **FX** button carries the whole chain. Hold <kbd>Ctrl</kbd> to copy instead of moving. Undo and redo work.

**On and off.** Bypass in Redwing and the **POWER** switch of Redwing's own plugins are one switch: green when on, red when off. A plugin that fails to load is marked and does not stop the project.

For an instrument with several outputs (such as Drums), right-click its track → **New track for an instrument output**: one MIDI track plays the instrument, and every output gets a track with its own fader and plugins.

## Routing and sends

A track's output goes to the master by default; choose another track to make a **bus** or a **group**, or **None** to let the track play only through its sends. A **send** copies the sound of a track to another place with its own level and pan: another track, the **sidechain** input of another track (the plugins there that have one hear it), the master, or device outputs, as a stereo pair or one channel. A send can start before or after the fader, or at an extra output of an instrument plugin (**Aux**). The master can play on more than one pair of outputs. It can also play on a track, for example to reach the headphone outputs through plugins of their own: that track is taken off the master (a loop cannot be made), and it still records only its own inputs. Changes to outputs, sends and cables go into Undo and Redo. In the **Routing** panel drag the end of a cable to another socket to move it. A second cable from **In** to a track that already records from the sound card adds one more input: the inputs of a track are mixed together into its take (a mono input plays on both sides of a stereo take). Up to 8 inputs per track.

![The Routing panel: tracks, the master and the outputs, joined by cables.](images/routing.png)

The **Routing** panel is a rack. Every track, the master, the sound card's **Inputs** and **Outputs** and the **MIDI** input are modules with sockets; a cable joins an output socket (right side) to an input one (left side). An output has a big socket for the stereo pair and two small ones for its left and right channels: from the pair you draw a stereo cable, from a channel a mono one. Drag from an output socket to an input socket (or to the body of a track or the master) to patch. A track's first cable from **Out** is its main output, the next ones are sends. Cables from **Inputs** or **MIDI** to a track's **In** set what the track records and arm it; removing the cable disarms it. Double click a send's cable (or right click, *Level, pan, mute...*) to set its level, pan, mute and pre fader; the wheel over a cable changes its level. Click a cable to select it (Delete removes it), right-click it for its menu, or cut several cables with a right-button drag across them. Drag the modules to arrange them, pan with the middle button and zoom with the wheel.

---
[← Markers and regions](Markers-and-regions) · [Automation →](Automation)
