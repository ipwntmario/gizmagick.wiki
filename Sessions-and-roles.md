# Sessions and roles

[Home](https://github.com/ipwntmario/gizmagick/wiki) · [Getting started](https://github.com/ipwntmario/gizmagick/wiki/Getting-started) · [Troubleshooting](https://github.com/ipwntmario/gizmagick/wiki/Troubleshooting)

## Select a session

Open the menu icon at the upper left. The session drawer lists **A Wizard’s Chronicle**, **Cyberspace Club**, and **Private Session**. The two named rooms synchronize online playback. Private Session is independent playback on your device.

Selecting a different session immediately releases the old session’s playback and pending choices. An online session then loads its current track and attempts to catch up. Switching sessions is not a way to keep two performances playing at once.

The browser remembers your session. Online URLs include a `?room=...` parameter, which takes precedence over that saved choice. To invite a listener, copy the browser address while you are in the desired online session and have them open it on their device.

## Set your name and role

1. In Sessions, open the three-dot **Options** button beside the online room.
2. Enter a **Display name**.
3. Select a **Role**.
4. Select the room to join it, or close the drawer if it is already active.

![Session drawer showing display name, Director role, and theme controls](https://raw.githubusercontent.com/wiki/ipwntmario/gizmagick/images/session-options.jpg)

Display name and role are saved separately for each room in this browser. Changes in an active room update your existing presence entry. Changing your name does not create a separate leave/join announcement. A blank name appears as **Anon** in the room.

| Role | Interface and capabilities |
| --- | --- |
| Director | Library and Database; shared track selection, playback, seek, queue, sections, modes, Auto-Play, and track volume |
| Observer-Member | Listens and sees clip/section/mode and transport information; shared playback controls are disabled; Library and Database are hidden |
| Member | Listens with a minimal track display; Library, Database, clip/section/mode controls, and transport are hidden |

All roles can change their device volume, use Settings, and choose their own session theme. Member and Observer-Member stay on the playback view on mobile and do not receive the Director’s primary navigation tabs.

Choose one Director for a session so the group has a clear conductor. Role selection is an app control, not an account login or password-protected room invitation.

## Start music for a group

1. Have everyone open the same online room.
2. Set the conductor to Director and the listeners to Member or Observer-Member.
3. Each device must enable audio when prompted.
4. The Director selects or queues the track. Each device loads the audio.
5. Check Users while participants are loading. New synchronized playback waits for everyone to be ready.
6. Use Play, or let the pending Play request start once loading and readiness complete.

The room sends coordinated commands and timing information. Each browser plays its own audio files; this is not a streamed microphone feed. Connection and device behavior can affect synchronization, especially when phones sleep or tabs are suspended.

## Users, readiness, and diagnostics

The online session indicator shows a people count. Tap or click it to open Users. Use **Pin users** to keep the panel open, **Unpin users** to let it dismiss normally, or **Collapse users** to close it. The Sessions drawer also lists users.

![Two local browser clients in the Users panel during synchronized playback](https://raw.githubusercontent.com/wiki/ipwntmario/gizmagick/images/online-users.jpg)

*This example uses the local Worker backend and a demonstration listener name.*

Join and leave events briefly appear beside the session indicator. Before playback, relevant entries can show **loading** or **ready**. These labels are hidden during active playback to reduce clutter; their absence then does not indicate a failure.

Enable **Show latency** in Settings → Interface for the app’s estimated connection latency. **Show clock offset** is a separate Developer option and reports the estimated difference between device and room time. Neither is an audio-volume control.

## Late joining and reconnecting

A listener who joins an active room loads its current track, enables audio, and catches up using the room state and Director timing. Closing the welcome panel or selecting a session may provide the necessary audio gesture; otherwise use **Enable audio**.

The app retries a lost WebSocket connection automatically. If you do not catch up, check the network, keep the page awake, and reload the room page. Confirm a Director is present. See [Troubleshooting](https://github.com/ipwntmario/gizmagick/wiki/Troubleshooting).

For a local installation, online rooms need the current Worker backend and online environment configuration. Selecting a named room alone does not start a backend. See [Music catalog and local setup](https://github.com/ipwntmario/gizmagick/wiki/Music-catalog-and-local-setup).
