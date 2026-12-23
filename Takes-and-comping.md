# Takes and comping

A clip can hold several **takes**: alternative recordings of the same part. Redwing keeps them inside the clip and shows them in **take lanes** under the track, so you can audition them and build the best performance from the pieces.

![Take lanes under the Guitar track. The clip plays the top take; the lanes below hold the others.](images/takes.png)

## Where takes come from

- **Recording over a clip.** If you record on a track where a clip already starts inside the new recording, the new pass becomes a take of that clip. It is the one that plays; the older sound moves to a take lane.
- **Loop recording.** Turn the loop on, start recording inside it and keep playing. Every lap becomes a take of one clip; the last lap plays and the earlier ones are in the lanes. (MIDI tracks do not make laps.)
- **Punch in/out.** Select a stretch of time on the ruler and press **Punch** on the transport bar (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd>). Record from before the stretch: the project plays up to the punch-in, only the stretch is recorded, and the recording stops at the punch-out while the music goes on. The new piece replaces what was under it; the rest of the old take stays on both sides. The punch follows the time selection, like Repeat.
- **Combine clips as takes.** Select several clips on a track, right-click → **Combine the selected clips as takes**. The first clip keeps the others as its takes.
- **Reverse as a new take** and **Render as a new take** (below).

## Showing the lanes and choosing

Right-click the track → **Show take lanes**. Then:

- **Click** a take lane to play that whole take.
- **Drag** across a take lane to use only that part of the take (swipe comping). Redwing splits the clip at the edges and crossfades.
- Drag a take **up or down** to swap it with another lane or to move it to a track.
- <kbd>T</kbd> switches to the next take, <kbd>Shift</kbd>+<kbd>T</kbd> to the previous one.
- Right-click a take lane for **Play this take**, **Use this take for the time selection**, **Render as a new take** and **Delete this take**.

## Render as a new take

**Render as a new take** bakes a take together with its stretch markers and pitch into a new audio file and adds it as another take. On a clip, the item menu has **Render item as a new take**: the rendered take becomes the one that plays. Clip gain and fades are not baked in, so they are never applied twice.

---
[← Editing clips](Editing-clips) · [Freeze, bounce and stacks →](Freeze-bounce-and-stacks)
