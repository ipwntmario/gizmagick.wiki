# Track library

[Home](https://github.com/ipwntmario/gizmagick/wiki) · [Playback and queue](https://github.com/ipwntmario/gizmagick/wiki/Playback-and-queue) · [Database and names](https://github.com/ipwntmario/gizmagick/wiki/Database-and-names)

The library is available in Private Session and to online Directors. Member and Observer-Member views hide it.

## Search

Type in **Search tracks**, or press the magnifying glass to focus the field. Search expands while you type and supports fuzzy title matching, including partial text and some spelling mistakes. It also matches the track’s original catalog name when you have renamed its display title.

Press Enter or Escape to leave the expanded search field. The query remains active; use its clear button or erase the text to show the full list again.

Search can reveal tracks your filters currently hide. These appear under **Outside current filters** after the ordinary matches. You can still play or queue those results; the filter settings stay as you selected them.

## Filters

Open the funnel button beside search.

![Track Library with track type and test status filters](https://raw.githubusercontent.com/wiki/ipwntmario/gizmagick/images/library-filters.jpg)

| Control | Effect |
| --- | --- |
| Dynamic | Include tracks with clips, sections, and possible modes |
| Simple | Include tracks that play as a single recording |
| Include | Include both test and non-test tracks |
| Exclude | Hide test tracks |
| Only test tracks | Show only tracks marked for testing |
| Show all tracks | Restore both track types and include all test statuses |

A test track can be either simple or dynamic. Its Test marker describes its catalog status, not a separate playback type. The filter badge counts active restrictions; the filter panel also reports how many tracks are shown.

Library filters are saved in this browser. Database filters are separate and reset when you close and reopen Database. If the list is empty, clear search and choose **Show all tracks**.

## Sorting and duration

Click **Title** to alternate between A–Z and Z–A. Click the clock header to alternate between shortest and longest duration. The library remembers your sort choice. Pinned tracks remain ahead of unpinned tracks, with the selected ordering applied inside each group.

Simple tracks show their recording duration. Dynamic tracks show an italicized **∑** duration: the sum of the loop points of all clips and their audio variants. This is a catalog size measure, not a countdown or a promise of playback length. Loops, mode changes, and your choice of ending determine how long a dynamic performance lasts. A dash means duration is unavailable.

Rows can show **Pinned**, **Test**, and **Dynamic** tags, plus **Playing** or **Queued** state. A long desktop title scrolls while you hover over it, subject to the system’s reduced-motion preference.

## Play and track actions

On desktop, use the row’s Play icon or double-click the title. On touch devices, tap the title. Open the three-dot menu for more control; long-pressing a mobile title opens the same actions.

When no track is loaded, the menu offers **Play** and **Add to queue**. While a track is loaded, it offers **Play**, **Load**, and **Add to queue**. Play and Load open a second group of timing choices:

| Choice | Current track | Requested track |
| --- | --- | --- |
| Play after ending/stopping current track | Takes a reachable musical ending, or fades out when no ending is selectable | Loads and starts |
| Play after stopping current track | Fades out directly | Loads and starts |
| Load after ending/stopping current track | Takes an ending when available, otherwise fades out | Loads and waits for Play |
| Load after stopping current track | Fades out directly | Loads and waits for Play |
| Add to queue | Keeps its present performance running | Preloads in the single next-track slot |

![Desktop Play submenu with the two replacement timing choices](https://raw.githubusercontent.com/wiki/ipwntmario/gizmagick/images/track-actions.jpg)

*The available menu depends on whether a track is already loaded.*

The row Play action behaves like **Play after ending/stopping current track** when another track is active. Replacing a paused track uses Stop rather than waiting for an ending. When an ending is already running, the normal ending choice lets it finish.

Track replacement can temporarily disable section, mode, seeking, and Play controls. The requested track is prepared while the old one releases. Use Undo before a reversible replacement completes if you change your mind.

Pinning and renaming are managed in [Database](https://github.com/ipwntmario/gizmagick/wiki/Database-and-names).
