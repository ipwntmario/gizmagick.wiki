# Music catalog and local setup

[Home](https://github.com/ipwntmario/gizmagick/wiki) · [Dynamic music](https://github.com/ipwntmario/gizmagick/wiki/Dynamic-music) · [Troubleshooting](https://github.com/ipwntmario/gizmagick/wiki/Troubleshooting)

This page is for people running a local copy or maintaining the music catalog. Ordinary listeners can use the hosted app without these steps.

## Run locally

Install Node.js 22.12 or newer and npm. Clone [the repository](https://github.com/ipwntmario/gizmagick), then run from `frontend`:

```sh
npm ci
npm run dev
```

Open the URL printed by Vite and choose **Private Session**. No room backend is required for independent playback. Use Play or Enable audio to unlock browser audio.

## Test an online room locally

Start the current backend in a second terminal, from `frontend`:

```sh
npm run dev:worker
```

Create or update `frontend/.env.local`:

```dotenv
VITE_ONLINE_MODE=true
VITE_WS_URL=/ws
```

Restart Vite after changing environment values. The development server proxies `/ws` to the local Worker on port 8787. Open two tabs using the same URL, for example `http://localhost:5173/?room=awc` if Vite is using 5173.

1. Keep the first tab as Director.
2. In the second tab, open the room’s Options and select Member or Observer-Member.
3. Enable audio in both tabs.
4. Select a track in the Director tab and wait for readiness.
5. Verify both receive the track, section, mode, and transport changes.

The current backend is the Cloudflare Worker in `worker`. The `server` directory is an older presence-only Express prototype and cannot drive the current playback controls.

## Test on another device with a tunnel

Run Vite and the local Worker, then expose the Vite port with an HTTPS tunnel, for example:

```sh
ngrok http 5173
```

Add the tunnel hostname to Vite’s `allowedHosts` in `frontend/vite.config.js` and restart Vite. If Vite chose another port, tunnel that port instead. Open the HTTPS tunnel URL on the other device with the same room parameter.

With `VITE_WS_URL=/ws`, the browser derives `ws://` for local HTTP and `wss://` for HTTPS, so one tunnel serves the app and proxied room connection. Production builds must use the deployed Worker’s secure WebSocket URL; the Vite development proxy is not part of the production build.

## Catalog files

The music library comes from `frontend/public/trackData.json`. It contains a `tracks` object keyed by stable track identifiers:

```json
{
  "tracks": {
    "Example Track": {
      "defaultDisplayName": "Example Track",
      "basePath": "/tracks/Example Track",
      "firstSection": "Main",
      "simple": false,
      "test": false
    }
  }
}
```

| Field | Meaning |
| --- | --- |
| Object key | Stable track identity used by metadata and room commands |
| defaultDisplayName | Default title shown to the user |
| basePath | Location of the track’s metadata and audio folder |
| firstSection | Section used to begin the performance |
| simple | `true` for linear playback; `false` for dynamic playback |
| test | Marks the track for the library’s test filters |

Under each track’s base path, provide `clipData.json`, `sectionData.json`, and an `audio` directory. Database renames are local display overrides; they do not change these identifiers or files.

## Clip metadata

`clipData.json` has a `clips` object. A clip describes an audio file or mode-to-file mapping, timing in seconds, and the next available clips.

```json
{
  "clips": {
    "Main_a": {
      "file": { "base": "Main_a.ogg", "intense": "Main_a_intense.ogg" },
      "loopStart": 0,
      "loopPoint": 8,
      "clipEnd": 10,
      "nextClip": ["Main_a"]
    },
    "End": {
      "file": { "base": "End.ogg" },
      "loopStart": 0,
      "loopPoint": 4,
      "clipEnd": 6,
      "nextClip": []
    }
  }
}
```

| Field | Purpose |
| --- | --- |
| file | Filename, or filenames keyed by mode; files are under `audio/` |
| loopStart | Offset used when entering a clip where applicable |
| loopPoint | Musical boundary for advancing to another clip, section, or queued mode |
| clipEnd | End of the audio, including any tail beyond the transition boundary |
| nextClip | Candidate next clip identifiers; branching choices are selected by the engine |

Keep the base arrangement under the mode key `base`. Alternate arrangements need timing that supports the intended shared clip boundaries. The example above is schematic; real timings must be authored for the recordings.

## Section metadata

`sectionData.json` has a `sections` object:

```json
{
  "sections": {
    "Main": {
      "defaultDisplayName": "Main",
      "firstClip": "Main_a",
      "nextSection": ["End"],
      "modes": ["intense"],
      "defaultBaseModeName": "calm"
    },
    "End": {
      "defaultDisplayName": "Ending",
      "defaultButtonName": "End",
      "firstClip": "End",
      "type": "end"
    }
  }
}
```

`firstClip` names a clip in the clip file. `nextSection` limits the destinations shown in playback. `modes` lists the alternate mode choices; the base mode is added by the interface. `defaultDisplayName`, `defaultButtonName`, and `defaultBaseModeName` provide friendly labels.

`type: "auto"` makes a section advance to its configured successor. `type: "end"` marks an ending. Ordinary sections can omit a type. Make sure every referenced section, clip, mode, and audio file exists.

Dynamic library duration sums each clip’s loop point for every referenced file variant. It excludes the significance of real looping/repetition and is not a fixed performance length.

## Validate changes

From `frontend`:

```sh
npm run lint
npm test
npm run build
```

Then verify actual browser playback, a transition or ending, and a two-device room when changing shared playback or music data. Automated checks do not verify every device’s real audio timing.

The scripts under `frontend/scripts` support audio processing and older metadata migration. `process-clips.mjs` requires FFmpeg/FFprobe and can convert audio or write metadata. Read its header before using it. Existing `.bak` metadata files are migration backups.

For the maintained development instructions and code layout, see the [repository README](https://github.com/ipwntmario/gizmagick/blob/main/README.md).
