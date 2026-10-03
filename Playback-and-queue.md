# Playback and queue

[Home](https://github.com/ipwntmario/gizmagick/wiki) · [Track library](https://github.com/ipwntmario/gizmagick/wiki/Track-library) · [Dynamic music](https://github.com/ipwntmario/gizmagick/wiki/Dynamic-music)

Private Session controls affect your device. In an online room, the Director controls shared playback. The observer’s visible playback buttons are read-only; the Member view hides them.

## Play, Pause, and Resume

The main transport button changes with playback state:

| Button | What happens |
| --- | --- |
| Play | Starts a loaded track, or loads and starts the queued track when nothing is loaded |
| Loading… | The audio is being prepared; wait for loading to finish |
| Pause | Fades down the current audio and pauses |
| Resume | Continues a paused performance |

Simple tracks resume from the position reached at the end of the pause fade. Dynamic tracks resume by restarting the paused clip from its beginning. This keeps their musical transition structure intact, so dynamic Resume is not a sample-accurate continuation from the middle of a clip.

Online Play waits for participants to become ready and schedules a coordinated start with a short lead time. Do not repeatedly press Play when a listener is still loading; inspect Users and ask them to enable audio.

## Seek in a simple track

An active or paused simple track shows elapsed time, a position bar, and total time. Drag or click along the bar to seek. With the bar focused, use:

| Key | Action |
| --- | --- |
| Left or Down | Back five seconds |
| Right or Up | Forward five seconds |
| Home | Beginning |
| End | End of the playable timeline |

In a room, the Director’s seek is shared. Seeking is unavailable for dynamic tracks and while a track replacement is pending.

## Queue the next track

1. Open the next track’s three-dot menu.
2. Choose **Add to queue**.
3. Expand the bottom **Track** indicator to inspect **Up next**.
4. End or stop the current performance when you are ready for the handoff.

![Expanded track indicator showing A Hearth of Mysteries up next](https://raw.githubusercontent.com/wiki/ipwntmario/gizmagick/images/up-next.jpg)

There is **one next-track slot**. Queueing a different track replaces the earlier queued choice; it does not build a playlist. The app preloads queued audio so it can be ready for the handoff. A failed preload can clear the queue.

An ordinary queued track does not end the current music. A looping dynamic track can continue until you choose an ending or Stop. If a reliable handoff countdown is available, a progress indicator appears and the queue may automatically peek open. You can expand or collapse it. Branching or looping endings may not have a reliable countdown.

## Auto-Play

The icon switch next to the track indicator controls whether an ordinary queued track starts after the current one stops. On mobile it appears with the transport controls. It defaults to on in a fresh browser and remembers your preference.

| Situation | Result |
| --- | --- |
| Ordinary queue, Auto-Play on | Next track loads and starts after release |
| Ordinary queue, Auto-Play off | Next track loads and waits for Play |
| Explicit Play action | Requested track starts after release, even with Auto-Play off |
| Explicit Load action | Requested track waits for Play, even with Auto-Play on |
| No queued track | Auto-Play does not select random music or create a playlist |

Selecting a track when nothing is loaded starts it independently of Auto-Play. To keep a first track waiting, use **Add to queue** instead.

## Stop and Quick Stop

Press Stop during playback to fade out over **Fade-out on Stop** in Settings. The default is six seconds. Zero stops immediately. For a composed ending on a dynamic track, choose its ending section instead.

For a quicker release, hold Stop for about half a second, or press Stop again while a normal stop fade is running. Quick Stop uses:

| Configured Stop fade | Quick fade |
| --- | --- |
| More than one second | Half a second |
| One second or less | Half the configured duration |

To prevent the next track from starting, press Stop again during the quick fade. Auto-Play pulses and temporarily locks. The next queued track can still load, but waits for Play; the previous Auto-Play preference returns after this stop.

## Undo

Use the curved-arrow button to undo the latest available action. **Ctrl+Z** on Windows/Linux or **Cmd+Z** on macOS does the same when focus is outside text inputs and no modal is open.

Undo can restore a previous queued track, section, or mode. It can also cancel a Stop while its fade is still running, restoring playback. Some track replacement actions also restore the preceding queue and pending ending.

Undo is time-sensitive. Completed transitions and completed stops disappear from the available history. Once a replacement’s ending is underway, its track-change Undo may no longer be offered. The disabled button means there is no reversible action left. There is no playback Redo control.

For a pending section or mode, selecting the same queued button again cancels that choice directly.
