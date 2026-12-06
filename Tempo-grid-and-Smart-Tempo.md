# Tempo, grid and Smart Tempo

## Tempo and time signature

Set the project tempo and the time signature next to the position display. Any signature works (4/4, 3/4, 6/8, 7/8, 12/8…); bars, the grid, the metronome accent and the piano roll follow it. When you type into the tempo field, only the number is edited. The **TAP** button next to it sets the tempo from your clicks: tap in time with the music (a pause of two seconds starts over); it averages the last eight taps.

Changing the tempo there moves everything with it: clips keep their bars, audio and takes are stretched (the pitch stays), and MIDI controllers, automation and markers move too. Undo brings it all back.

## Tempo changes

Right-click the ruler, or press <kbd>Shift</kbd>+<kbd>C</kbd>, to change the tempo and the time signature from any point. Clips can stay in time (they keep their place), move with the tempo, or move and stretch to fit. A time selection limits the change to that part.

## Smart Tempo

**Edit → Smart Tempo** analyses the selected audio clip, finds its tempo (between 60 and 200 BPM) and the position of every beat, and tells you how clear the beat is. You then choose:

- **Set the project tempo**: the project gets the detected tempo and the first beat found becomes the first beat of a bar.
- **Follow the performance (tempo map)**: for a live player whose tempo drifts. Redwing makes one tempo per bar from where the beats really are, smoothed over three bars, and adds a tempo change only where it moved.

If the detector picked half or double of the tempo you feel, use the choice **Twice as fast** or **Half as fast** in the same window. Audio is never changed by Smart Tempo; the grid adapts to the audio. To bring the audio onto an existing grid, use **Auto stretch markers**.

> [!NOTE]
> **It needs clear hits**
>
> Smart Tempo works best on drums, plucked or strummed instruments and anything with distinct attacks. For a smooth pad or a long sustained vocal it will say that no steady beat was found.

---
[← Freeze, bounce and stacks](Freeze-bounce-and-stacks) · [Markers and regions →](Markers-and-regions)
