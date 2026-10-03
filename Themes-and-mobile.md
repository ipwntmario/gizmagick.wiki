# Themes and mobile

[Home](https://github.com/ipwntmario/gizmagick/wiki) · [Volume and settings](https://github.com/ipwntmario/gizmagick/wiki/Volume-and-settings) · [Sessions and roles](https://github.com/ipwntmario/gizmagick/wiki/Sessions-and-roles)

## Choose a session theme

1. Open **Sessions** at the upper left.
2. Open **Options** beside the desired session, including Private Session.
3. Press **Theme**.
4. Select a theme and inspect its live sample preview.
5. Press **OK** to apply it, or **Cancel** to retain the previous choice.

![Theme picker with a Castle preview and available theme groups](https://raw.githubusercontent.com/wiki/ipwntmario/gizmagick/images/theme-picker.jpg)

Themes are personal browser preferences saved separately for each session. You can preview an inactive session’s theme without joining its room. Applying a theme changes its appearance when you use that session; it does not select music or change other users’ screens.

| Group | Themes |
| --- | --- |
| Standard | Dark, High Contrast Dark, Light, High Contrast Light |
| Fantasy | Signet, Castle |
| Tech | H4ck3r |

Fresh session defaults are **Dark** for Private Session, **Castle** for A Wizard’s Chronicle, and **H4ck3r** for Cyberspace Club. Older versions may label Castle as Castle (Torchlit).

High Contrast themes use flatter surfaces and clearer control boundaries. Signet and Castle offer a wand-style cursor effect; H4ck3r offers green terminal characters. Toggle effects in Settings → Interface → **Cursor effect**. Cursor effects and scrolling titles respect system reduced-motion preferences.

## Mobile navigation

The Director/private mobile layout opens **Track Library** first. Its bottom bar normally offers **Track Library**, **Play Controls**, and **Playlists**.

<img src="https://raw.githubusercontent.com/wiki/ipwntmario/gizmagick/images/mobile-library.jpg" alt="Mobile Track Library with the bottom track shortcut and navigation tabs" width="390">

Use **Play Controls** for Clips, Modes, Sections, and transport. The bottom Track indicator also opens the controls from other views. A compact Play/Pause button beside that shortcut lets the Director control playback without leaving the library.

<img src="https://raw.githubusercontent.com/wiki/ipwntmario/gizmagick/images/mobile-controls.jpg" alt="Mobile dynamic playback showing Clips, Modes, Sections, and transport" width="390">

In Play Controls, tap the Track indicator to expand the next-track information. It can peek open when a handoff countdown becomes available. Member and Observer-Member use a display-only mobile indicator and stay on the playback view.

If **Show Play Controls button on mobile** is disabled under Developer settings, use the Track indicator to reach the controls. **Playlists** currently displays a Coming later message; it cannot create or save playlists.

## Action sheets and gestures

Long-press a library track to open its actions. The three-dot button opens the same bottom sheet. Database tracks likewise support long-press or their three-dot button for Pin and Rename.

<img src="https://raw.githubusercontent.com/wiki/ipwntmario/gizmagick/images/mobile-actions.jpg" alt="Mobile track action sheet with Play, Load, and Add to queue" width="390">

Choose Play or Load to reveal their replacement timing options when a track is loaded. Use **Back** to return to the first action group. Drag the sheet down or tap outside to dismiss it. Mobile rename dialogs also slide up and can be dismissed without saving.

Sessions slides in from the left; the app menu slides in from the right. Close a drawer with its trigger, by tapping outside it, or by swiping it toward the edge it came from. Long-pressing a session entry opens its options; its three-dot button does the same.

## Keyboard use

The main controls use keyboard-focusable buttons. Useful shortcuts are:

| Focus/location | Key | Action |
| --- | --- | --- |
| Library track title | Enter or Space | Play the track |
| Library resize handle | Left/Right | Adjust library width |
| Simple-track position bar | Arrows, Home, End | Seek |
| Outside inputs and modals | Ctrl+Z / Cmd+Z | Available playback Undo |
| Search field | Enter or Escape | Leave expanded search, retaining query |
| Sessions, app menu, Settings, About, theme picker, action sheet | Escape | Close the active panel |

On desktop, closing a track submenu with Escape first returns to its main actions when applicable. Database has an explicit Close button; use save/cancel for its rename dialog.
