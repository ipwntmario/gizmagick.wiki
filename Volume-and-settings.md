# Volume and settings

[Home](https://github.com/ipwntmario/gizmagick/wiki) · [Playback and queue](https://github.com/ipwntmario/gizmagick/wiki/Playback-and-queue) · [Themes and mobile](https://github.com/ipwntmario/gizmagick/wiki/Themes-and-mobile)

## Device volume and mute

Open the upper-right app menu. **Device volume** says **Only this device** and provides a 0–100 slider plus Mute/Unmute. All session roles can use it.

![App menu with local device volume, Database, and Settings](https://raw.githubusercontent.com/wiki/ipwntmario/gizmagick/images/app-menu.jpg)

The volume section opens expanded in a fresh browser. Its chevron collapses or expands it, and the app remembers that layout choice. Device volume and mute levels themselves reset when the app is reloaded in v0.2.2.

Muted audio does not stop the room’s music or change another listener’s volume. Also check your operating system, browser tab mute, and speaker/headphone level if sound is missing.

## Track volume

Use the speaker button beside the Track indicator to open **Track volume (set for all players)**. On mobile it appears beside the transport. The control is unavailable without a loaded track and is disabled for listening roles.

In Private Session it adjusts the current track on your device. Online, the Director broadcasts its value to the room. The app remembers the Director’s chosen value per track in that browser and recalls it when loading that track.

Device volume and track volume combine. A track at 50% with your device slider at 50% produces roughly a quarter of the full digital gain before any system volume setting. Either slider at zero, or device Mute, produces silence.

## Playback settings

Open App menu → **Settings**.

| Setting | Behavior in v0.2.2 |
| --- | --- |
| Fade-out on Stop | 0–30 seconds; 0 is immediate; default 6 seconds; resets on app reload |
| Pause fade | Controls the pause fade; input accepts 0–30, but playback uses a minimum of 1 second; positive values are remembered |
| Cursor effect | Enable theme cursor effects; saved locally and respects reduced motion |
| Show latency | Show estimated connection latency in Users; off by default and saved locally |

Simple-track Resume uses the pause-fade duration for its fade-in. Dynamic Resume restarts the current clip without that fade-in. In a room, each browser uses its own fade preferences unless a command supplies a specific fade override, such as Quick Stop.

![Settings panel with playback fades, interface toggles, and About Gizmagick](https://raw.githubusercontent.com/wiki/ipwntmario/gizmagick/images/settings.jpg)

## Developer options and status history

Press the **Settings** title five times in quick succession to reveal **Developer**. The unlock lasts for the current app instance; its option values are saved separately.

| Option | Purpose |
| --- | --- |
| Show Play Controls button on mobile | Add or remove the dedicated playback tab; the bottom track indicator still provides access |
| Show status bar | Show current loading/playback state and the history control |
| Show clock offset | Show the estimated room-clock difference in Users |
| Use monochrome logo | Use the monochrome Gizmagick logo in About |

The optional status bar reports state such as loading, playing, paused, stopped, or failed loads. Open its history button to see timestamped updates for the current app instance, then close it to return to the compact bar. The history is not a persistent log across reloads.

## About and update notes

Use **About Gizmagick** at the bottom of Settings. Its tabs are:

| Tab | Contents |
| --- | --- |
| How it works | Tracks, sections, modes, and the playback flow |
| Latest update | Current version and feature changes |
| Previous updates | Earlier release notes, newest first |

The welcome panel stops reopening after this browser views the latest update. It returns when the latest notes change. The guided **Tutorial** button is marked **Coming later** and is disabled.

## Saved preferences

| Remembered locally | Scope |
| --- | --- |
| Session choice | This browser; an explicit URL room overrides it |
| Display name, role, and theme | Separate values per session/room |
| Pins, display-name overrides, library filters and sorts | This browser |
| Auto-Play, track volumes, pause fade, interface toggles | This browser; some current Director values are broadcast to a room |
| Clip-panel expansion and menu-volume expansion | This browser |

Current playback, queue contents, Undo history, status history, device volume/mute, and the normal Stop fade preference are not restored as local preferences after a reload. An online room may restore its current shared playback state when you reconnect. Private/incognito windows and clearing site storage can remove saved settings.
