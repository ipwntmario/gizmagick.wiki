# Database and names

[Home](https://github.com/ipwntmario/gizmagick/wiki) · [Track library](https://github.com/ipwntmario/gizmagick/wiki/Track-library) · [Dynamic music](https://github.com/ipwntmario/gizmagick/wiki/Dynamic-music)

Open the upper-right app menu and choose **Database**. It is available in Private Session and to Directors. Database browses the installed music catalog and lets you personalize display labels.

## Browse the music hierarchy

![Database with a dynamic track expanded into sections and modes](https://raw.githubusercontent.com/wiki/ipwntmario/gizmagick/images/database.jpg)

Click a track title or its **+** button to reveal sections. Expand a section to reveal mode names, including its base arrangement. Use **−** to collapse an item. **expand all** loads and opens all currently filtered tracks and their sections; **collapse all** closes them.

Markers identify pinned, test, and dynamic tracks. Sections under simple tracks can appear subdued because those tracks do not expose the same interactive musical structure.

Database **Filters** use the same Dynamic/Simple and test-status choices as the library, but apply only to Database. They reset on reopening the panel. **Sort** offers A to Z or Z to A, remembers its own choice, and keeps pinned tracks first. Database does not have the library’s title-search or duration-sort controls.

## Pin favorite tracks

1. Open a track’s three-dot action menu.
2. Choose **Pin**.
3. Return to the library to find the pinned track before unpinned tracks.

Use **Unpin** to remove the priority. On mobile, long-pressing a database track also opens its Pin/Rename action sheet.

Pinning affects catalog ordering, including the library. It does not add the track to the playback queue or start it.

## Rename a track

Open the track’s three-dot menu and choose **Rename**. Enter a display name and press **save**, or **cancel** to discard the edit. The library and track indicator use the saved display name.

## Rename sections and modes

Expand the track first. For a section or mode, use the pencil button. Double-clicking its label on desktop or long-pressing on touch also opens Rename.

| Item | Editable labels |
| --- | --- |
| Track | Display name |
| Section | Display name and optional short button label |
| Base mode | The section’s base-arrangement display name |
| Alternate mode | Mode display name |

![Section rename dialog with separate Name and Button fields](https://raw.githubusercontent.com/wiki/ipwntmario/gizmagick/images/rename-section.jpg)

A short section button label is useful when its full title is too long for playback controls. For example, keep **Building tension** as the section name and use **Tension** as its button label. A blank custom button field falls back to the track’s default button label when provided, otherwise to its section name.

If a field differs from its default, **reset to default** appears beside it. Reset the field and press **save** to apply the restoration. Clearing a custom name also restores its default.

On mobile, rename dialogs slide up from the bottom. Drag down or tap outside to dismiss without saving.

## Where these changes live

Pins and name overrides are stored in this browser’s local storage. They are not sent to other room participants, written into the audio metadata, or synchronized between your devices. Another listener can see the same music under different display names.

Clearing the app’s site storage removes these preferences. There is no in-app export/import or global catalog-editing workflow. To add recordings or change musical transitions, edit the underlying catalog files as described in [Music catalog and local setup](https://github.com/ipwntmario/gizmagick/wiki/Music-catalog-and-local-setup).
