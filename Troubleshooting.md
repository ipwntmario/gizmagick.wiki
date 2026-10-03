# Troubleshooting

[Home](https://github.com/ipwntmario/gizmagick/wiki) · [Sessions and roles](https://github.com/ipwntmario/gizmagick/wiki/Sessions-and-roles) · [Volume and settings](https://github.com/ipwntmario/gizmagick/wiki/Volume-and-settings)

## No sound

1. Press **Enable audio** if prompted, or interact with Play/the session selector.
2. Open the app menu and check **Device volume** and **Mute**.
3. Ask the Director to check **Track volume**; either digital volume at zero silences the music.
4. Check browser tab mute, system output device, headphones/speakers, and system volume.
5. Verify the track finished loading and is playing rather than paused or merely loaded.

If a phone or background tab suspended audio, return to the page and enable audio again. In a room, let the device catch up after unlocking. Keep listening pages awake during the session.

## Online Play does nothing

Open Users and look for participants still loading or not ready. Each device must load the track and have browser audio running. Have those listeners return to the page and choose Enable audio if necessary. New online playback waits for all participants; the app has no user-facing Force Play button.

Check that the conductor is **Director** and everyone opened the same room URL. A Member/Observer-Member cannot start or change shared playback.

## Missing library, Database, or music controls

| Symptom | Likely explanation |
| --- | --- |
| Library and Database are absent | Online Member or Observer-Member role |
| Only the track indicator is visible | Member’s minimal interface |
| Controls are visible but disabled | Observer-Member, loading, automatic transition, or pending track replacement |
| No mode buttons | Current section does not offer alternate modes |
| No section choices | Current section has no selectable destinations, or the track is simple |
| Desktop library disappeared | It was collapsed; use Expand track library at the left edge |
| No mobile Play Controls tab | Developer setting disabled it; tap the bottom Track indicator |

Use Sessions → the room’s Options → Role to check your view. Wait for a replacement handoff before expecting normal section/mode/seek controls to return.

## Search or filters hid a track

Clear the search field and use Library Filters → **Show all tracks**. Test tracks can be hidden independently from Dynamic/Simple types. Search matches outside the selected filters appear in a separate results group.

Custom display names can make a familiar recording look different. Inspect Database or search by its original title. Database filters do not change library filters and are reset when Database reopens.

## A queued track does not start

An ordinary queued track waits for the current performance to finish or stop. A dynamic loop will not end just because you filled the queue. Choose an ending or Stop.

After the old track releases, Auto-Play off leaves the next track loaded and waiting. Explicit **Load** actions also wait even when Auto-Play is on. A Stop pressed during Quick Stop temporarily suppresses the next start. Press Play when ready.

The queue has only one slot. A later Add to queue replaces the earlier choice, and a failed preload may remove the choice entirely.

## A section or mode change takes time

Changes apply at musical clip boundaries. A queued highlight or progress indicator means the current phrase is still finishing. It is not an immediate crossfade or a seek to another point in the recording.

Automatic transitions can be locked, and track replacement can lock controls. Use a choice actually offered by the current section, or Undo while the pending change is reversible.

## Stop or Undo seems unavailable

Stop is enabled during active playback. It is disabled when stopped, paused, or restricted by role, and can also be affected by a pending replacement. The main button resumes paused playback; a track replacement can stop a paused track.

Undo only covers actions still in its history. An instantaneous Stop has no fade to undo; a finished fade or committed transition cannot be undone. Ctrl+Z/Cmd+Z uses ordinary text editing while you are in a field and does not trigger playback Undo when a modal is open.

## Tracks fail to load

Check your connection and retry the track. Audio and metadata must be available from the hosting server. For more detail, reveal Developer settings by pressing the Settings title five times, enable **Show status bar**, and inspect the current message/history.

For a custom installation, check `trackData.json`, the referenced `basePath`, `clipData.json`, `sectionData.json`, and audio filenames, including capitalization. See [Music catalog and local setup](https://github.com/ipwntmario/gizmagick/wiki/Music-catalog-and-local-setup).

## Room is empty or synchronization is lost

Confirm the same named online session and URL on all devices. Check that the Director remains connected and that your page is awake. The app retries dropped connections automatically; reloading the correct room page can restore its state and catch-up.

On a local setup, verify online mode, WebSocket configuration, and the Worker process. The old Express server does not implement the current playback protocol. HTTPS pages need a secure WebSocket connection; the local Vite `/ws` proxy can serve this through an HTTPS tunnel.

Latency and clock offset help diagnose connection timing, but are estimates. A successful two-tab local test does not guarantee identical timing on different phones, audio hardware, or networks.

## Preferences or version differ between devices

Themes, pins, names, filters, and other personal preferences live in each browser. They do not synchronize to another device. Reloading resets some temporary settings, including device volume/mute and the normal Stop fade. Clearing site storage removes saved preferences as well, so use individual reset controls first when appropriate.

This wiki documents v0.2.2. Older releases use **Wizamp**, earlier role names, or a different menu layout. Check Settings → About → Latest update. The live site can lag the repository release.

For an unresolved issue, [open a GitHub issue](https://github.com/ipwntmario/gizmagick/issues) with the app version, browser/device, session and role, track name, expected behavior, actual behavior, and repeatable steps. Include a relevant screenshot or status message.
