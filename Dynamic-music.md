# Dynamic music

[Home](https://github.com/ipwntmario/gizmagick/wiki) · [Playback and queue](https://github.com/ipwntmario/gizmagick/wiki/Playback-and-queue) · [Database and names](https://github.com/ipwntmario/gizmagick/wiki/Database-and-names)

A simple track plays a recording from beginning to end. A dynamic track performs a sequence of clips, loops, section transitions, and optional alternate arrangements. You steer it with the choices the track provides.

## Tracks, sections, modes, and clips

| Term | Meaning | Example |
| --- | --- | --- |
| Track | A complete selectable piece of music | BleepBloop with Modes |
| Section | A musical part inside that track | Intro, Main, End |
| Mode | An alternate arrangement within a section | original key or keychange |
| Clip | An audio segment used to build the performance | One phrase in the Main section |

Each track has its own transition map. A section button only appears when the current section supports that destination. Modes can differ from section to section, and many tracks have none.

## Read the controls

![Dynamic controls ordered as Clips, Modes, Sections, transport, and Track](https://raw.githubusercontent.com/wiki/ipwntmario/gizmagick/images/dynamic-controls.jpg)

The layout runs from the most detailed musical level to the whole track: **Clips → Modes → Sections → Track**. The Sections heading identifies the current section. The active mode has its own highlight; a pending mode or section is marked as queued and can show transition progress.

Expand **Clips** with the small chevron above the controls to see the current clip’s progress. Collapse it with the chevron in its heading. The app remembers that preference. This bar measures the clip, not total track completion, and cannot be used to seek a dynamic track.

## Change a section

1. Choose one of the available section buttons.
2. The app queues the destination while the current music continues.
3. At the next musical transition, the performance enters that section.

Choose the same queued section again to cancel it, or use Undo while the change remains reversible. Choosing another destination replaces the pending section choice.

Automatic sections move to their configured successor without a manual request. Their forced transition can appear locked. A looping section can remain active until you choose an exit; the ∑ duration in the library does not limit how long it loops.

## Change a mode

Select another mode to queue an arrangement change at the next clip boundary. The current section stays the same. Select the queued mode again to cancel it, or use Undo.

The base arrangement may have a descriptive name such as **original key** rather than **base**. Its name and the alternate-mode labels can be customized in Database. A new section can offer a different set of modes; use the choices shown for that section.

## Finish a dynamic track

Use an available ending section, often named **End**, for the track’s authored finish. Ending buttons receive a distinct visual treatment. When the ending completes, the track stops and the next-track/Auto-Play rules apply.

Some sections cannot reach an ending directly, and some tracks have no ending. Use Stop for those situations. **Play after ending/stopping current track** takes an ending when selectable and otherwise fades out; **Play after stopping current track** always uses a stop fade.

## Try the example track

1. Include test tracks in Library Filters.
2. Play **BleepBloop with Modes**.
3. Let Intro advance automatically to Main.
4. Choose **keychange** and listen when the next clip starts.
5. Return to **original key**, or choose **End** to finish.

The example catalog can change. If this track is absent, look for another Dynamic track with mode buttons. An online Observer-Member can watch these controls, but only the Director can change the room’s music.
