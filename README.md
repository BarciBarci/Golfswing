# ⛳ Golf Swing Analysis

A web app for analyzing golf swings: load a swing video and play it back in
**slow motion**. **Lines and circles in various colors** can be drawn directly
on the video to check e.g. the spine angle, head position, or swing path.

The app is a pure **static website** (HTML/CSS/JavaScript, no build step) – it
runs locally in the browser, on desktop as well as on iPhone/iPad (iOS) and
Android. **Nothing is uploaded**; all data stays on your device.

**Current version: 1.2.1 “David Edition”** – see [CHANGELOG.md](CHANGELOG.md)
for the version history. The version is shown in the footer of the app and
maintained in `app.js` (`APP_VERSION`); the edition name is shown as a badge in
the header.

## Features

- 📂 **Open video** by click or drag & drop (MP4/WebM/MOV, etc.)
- ✂️ **Trim video**: cut off the start and end (set start/end), save as a file or analyze directly
- 🐢 **Playback speed** continuously adjustable from **0.1× to 1×** (slider + quick presets: 0.1× / 0.25× / 0.5× / 1×)
- ⏮⏭ **Single-frame stepping**: tap once for one frame, press and hold to step through frame by frame; the current frame number is shown in the player (also with `←`/`→`)
- 📏 **Lines** and ⭕ **circles** in 9 colors drawn directly on the video (mouse or touch)
- 🖐 **Move**: drag individual grips (line endpoints, circle center/edge) – or grab the whole line/circle and move it (key `M`)
- ✏️ **Stroke width**: adjustable per line/circle from 1× to 3× – toolbar for new shapes, −/+ in the list (keys `[`/`]`)
- 👁 **Time window** per overlay (from/to): lines/circles only appear during a specific part of the swing – by default they are always visible
- 🎚 **Timeline slider** directly below the video to jump to any position (frames update live while dragging)
- ↩ **Undo**, delete individually or all, visibility toggle per element
- 💾 **Export/import** overlays as JSON (e.g., to share with your coach)
- 📦 **.glf project format**: save the video together with the trim and all overlays in one file and reopen it later – lossless, because the original video is included
- 🎬 **Video export with overlays**: save the trimmed swing with all lines and circles **burned into the picture** as a normal video file – in the selected **Speed** (slow motion), ready to share with your coach
- ⌨️ **Keyboard**: `Space` play/pause · `←`/`→` single frame · `L`/`C`/`M` tool · `[`/`]` thickness · `Esc` cancel · `Ctrl+Z` undo

## Use on your phone (iPhone / Android)

### 📲 Recommended – Install the app ("Add to Home Screen")

The recommended way: the app is installed on the home screen like a real app,
starts full screen from its own icon and **works offline** – no web server and
no internet needed after the first visit.

1. On the phone, open **https://BarciBarci.github.io/Golfswing/** once (with internet).
2. Add the app to the home screen:
   - **Android (Chrome):** menu ⋮ → **„Add to Home screen“** – or tap **„Install
     app“** when the browser offers it. An icon appears on the home screen.
   - **iPhone (Safari):** Share button (□↑) → **„Add to Home Screen“**.
3. Done – start the app from the home-screen icon. It opens **offline, full
   screen**, like a native app.

Everything runs on the phone itself: videos are chosen from the device file
picker and **never leave the phone**. When you push an update to GitHub, wait
about a minute, then open the app online once – the new version is loaded
automatically and cached again.

### Alternative – Use the web app directly in the browser (no install)

No install needed – the same app runs in the phone's browser:

- Open **https://BarciBarci.github.io/Golfswing/** in Chrome (Android) or
  Safari (iPhone).
- **From your computer's local server** (same Wi-Fi): in the project folder run

  ```sh
  python3 -m http.server 8000
  ```

  then open `http://<computer-IP>:8000` on the phone – find the IP address
  with `ipconfig` (Windows) or `ifconfig`/`ip a` (Mac/Linux), e.g.
  `192.168.1.42`.
- **Fully local, no server at all:** download the repository as a ZIP (GitHub
  → green **„Code“** button → **„Download ZIP“**), unpack it and open
  `index.html` – on Android with **Firefox** (the file manager offers
  „Open with Firefox“), on iPhone with an HTML viewer app (e.g. „Documents“).
  The app is designed to work from `file://` as well.

### Tip: host on GitHub Pages instead

Once the project is pushed to GitHub, the page is available
anywhere via `https://BarciBarci.github.io/Golfswing/` – no computer in the
same Wi-Fi needed. „Add to Home Screen“ works there the same way.

## Android app (F-Droid)

In addition to the desktop/web version, the repository contains a complete
**Android app** in the `android/` folder. It is a small wrapper that embeds
exactly these web files (no copy – the files above stay the single source of
truth) and can be published on **F-Droid**. It runs fully offline and needs no
Internet permission. Videos and `.glf` projects are opened via the system file
picker and saved to `Downloads/GolfSwingAnalysis/`.

→ Build instructions, release process and the F-Droid metadata template are in
[`android/README.md`](android/README.md).


## Run locally

Simplest: open `index.html` in your browser (double-click). Alternatively, use
a local server:

```sh
# Python
python3 -m http.server 8000
# then open http://localhost:8000
```

## How to use

1. **Select a video or a .glf project** – by click (🎥/📁) or drag & drop (the file stays on your device).
2. **Step 1 – Trim:** cut off the start and/or end (scrub to a position and press “Start = position”/“End = position”, or type the times). Optionally “💾 Save as file”. Then “Apply & Analyze”.
3. **Step 2 – Analysis:** set the speed (e.g. 0.25×), jump with the slider or step frame by frame (`⏮`/`⏭`). The slider is limited to the trimmed range; at its end playback jumps back to the trim start.
4. Choose the 📏 or ⭕ tool, pick a color and stroke width (▬), and draw directly on the video.
5. In the **Overlays** list, set a time window per element, toggle visibility, adjust width, or delete it.
6. Optionally, **export**/import the overlays as JSON, save the whole project as a **.glf** file, or export the trimmed swing with **burned-in lines and circles** as a video (“🎬 Save video”).

**Tip for posture analysis:** Pause e.g. at the top of the backswing, draw a
line along the spine, and set the time window (from/to) tightly around that
moment. While playing, you can see at exactly the right position whether the
alignment is correct.

## Project structure

```
Golfswing/
├── index.html   # UI structure
├── styles.css   # Styling (dark theme, mobile-optimized)
├── app.js       # Logic: video, trim, speed, drawing, .glf
├── LICENSE      # MIT license
├── android/     # Android wrapper for F-Droid (see android/README.md)
└── README.md
```

## Trimming the video

After opening a video, the app always starts in **Step 1 – Prepare trim**: this
is where you cut away the beginning and the end, so that only the actual swing
(e.g. from address to finish) remains for the analysis.

**Setting the trim range**

- Scrub or play the video to the desired position and press **“Start =
  position”** or **“End = position”** – or type the times in seconds directly
  into the Start/End fields (empty = beginning/end of the video).
- The timeline slider below the video shows you exactly what is kept: the
  **kept part is green**, the cut-off parts are **gray**.
- **▶ Play** browses the whole video; **Play range** plays only the selected
  range. The resulting length is displayed next to the buttons.

**Finishing the trim**

- **“Apply & Analyze”** – the cut is applied (in memory) and the analysis
  starts immediately. From now on the timeline slider is limited to the trimmed
  range, and when playback reaches the end it **jumps back to the trim start**
  so you can watch the swing again and again. The frame-step buttons (⏮/⏭)
  also stay inside the trimmed range.
- **“💾 Save as file”** – records the trimmed range in real time and downloads
  a **standalone video file** (WebM in Chrome/Firefox, MP4 in Safari). This is
  a re-encoded copy: it takes as long as the range itself (e.g. 10 s for a 10 s
  swing) and has no overlays. Afterwards the trim is applied and the analysis
  continues. If your browser does not support recording, trimming still works
  – you just use “Apply & Analyze”.
- You can always go back: the green banner in the analysis view offers **“✏️
  Adjust trim”** (re-open the trim step with your current values) and **“Reset
  trim”** (analyze the whole video again).

**Tip:** Cut tightly around the swing. The analysis (slow motion, frame
stepping, overlays) then focuses exactly on the movement you want to check.

## Saving with lines and circles – the .glf project format

During the analysis you draw lines and circles on the video (color, stroke
width, time window, visibility). To save all of this **together with the
trimmed video**, use **“💾 Save .glf”** in the Overlays panel. A
`swing-analysis.glf` file is downloaded.

**What is stored in a .glf file:**

- the **video** – if a trim is active, the **trimmed range** is embedded
  (recorded once when saving, so saving takes as long as the range); without a
  trim, the original video is embedded (instant and lossless)
- the **trim** (start/end) if the full video is embedded
- **all overlays**: lines and circles with color, stroke width (1×–3×), time
  window (from/to) and visibility setting
- the **frame rate**, the current **playback speed** and the default **stroke
  width**

**Reopening a .glf project:** On the start screen choose **“📁 Load .glf
project”** or drag the file onto the drop zone. The video and all overlays are
restored and you continue directly in the analysis mode – a trim that was cut
is already part of the video.

**Saving time:** Without a trim, saving is immediate and lossless because the
original video is just copied into the file. With an active trim, the trimmed
range is recorded once in real time (like “Save as file”, with a progress
indicator) and that recording is embedded – so the .glf contains exactly the
trimmed video, and the overlay time windows are shifted to the new timeline.
In technical terms, a .glf file is a binary container: the magic bytes `GLF1`,
a JSON metadata block (trim, overlays, settings), followed by the video data.
It can only be opened by this app.

**Note on file size:** Because the .glf file contains the (trimmed) video, it
is at least as large as that video. For sharing with a coach, use cloud
storage or a USB stick rather than email.

**Difference to “Save as file”:** “Save as file” creates a standalone,
re-encoded video without overlays; “Save .glf” saves the complete, editable
project with all lines and circles; “🎬 Save video” creates a video with the
lines and circles burned into the picture (see below).

## Export as video with burned-in lines and circles

Next to **“💾 Save .glf”**, the **“🎬 Save video”** button creates a regular
video file in which the lines and circles are **painted directly into the
picture**:

- It records exactly the **trimmed range** (the whole video if no trim is set)
  and bakes in all visible overlays, including their **time windows** – the
  result looks like the analysis playback.
- The clip is recorded at the **Speed** setting, so it really plays in slow
  motion: at **0.25×** a 6‑second swing becomes a ~24‑second video. At **1×** it
  is real time. The Speed controls are locked while exporting.
- The export requests the **native resolution of the trimmed video** (e.g.
  1920×1080 in → 1920×1080 out). The final encoded size is up to the
  browser/OS encoder; after saving, the status line reports what was actually
  produced (“native resolution … kept”, or the size your browser used instead).
  If the device cannot allocate a canvas at the native size (memory limit,
  e.g. very large 4K/8K videos on phones), the export stops with a clear
  message instead of silently downscaling. The small preview shown during
  recording is only a display thumbnail.
- The format is the same as “Save as file” (**WebM** in Chrome/Firefox, **MP4**
  in Safari). The file is called `golf-swing-overlay.webm`/`.mp4`.
- A progress indicator is shown in the Overlays panel, and the export buttons
  plus the Speed controls are disabled while the recording runs.
- The video is **video-only** (no audio) and **not editable** – for later
  editing keep using the **.glf** project.

**Tip:** Use the per-overlay time windows to show a line or circle only for the
part of the swing where it matters; exactly that timing is preserved in the
exported video.

## Notes

- **iOS:** The video is displayed inline via `playsinline`; please don't
  expect YouTube/download links – local files are loaded.
- **Formats:** MP4 with H.264 codec is most compatible. WebM works in
  Chrome/Firefox, MOV usually works too. Phone videos with rotation metadata
  are exported upright.
- **HEVC/H.265 videos:** Phone cameras often record HEVC/H.265. Chrome on
  Linux (and some Windows setups) cannot decode it – the app then shows
  „This video cannot be decoded by your browser.“. Convert such videos to
  MP4 (H.264), e.g. with ffmpeg:

  ```sh
  ffmpeg -i video.mp4 -c:v libx264 -crf 23 -pix_fmt yuv420p -movflags +faststart video_h264.mp4
  ```

  …or set the phone camera to record H.264 instead of HEVC.
- **Saving the trim as a file:** exporting creates a re-encoded copy of the
  range (WebM in Chrome/Firefox, MP4 in Safari). Recording runs in real time.
  In browsers without support, trimming still works – the cut is then just
  applied for the analysis.
- **Resolution across browsers and OS:** The export always requests the
  native size of the trimmed video. All current browsers (Chrome/Edge on
  Windows/Android, Firefox, Safari on macOS/iOS) capture a canvas at its
  backing-store size, so the output normally matches the source exactly.
  The **actual encoded size is shown in the status line** after saving, so a
  platform whose hardware encoder adjusts the resolution is visible instead of
  silent. Very large frames (8K) may exceed a phone's canvas/memory limit; the
  app then stops with a message rather than exporting a smaller video.
- **No audio in recorded videos:** the re-encoded trimmed videos (both “Save
  as file” and the trimmed video embedded in a .glf) and the video export with
  burned-in overlays (“🎬 Save video”) are video-only – they do not contain the
  original sound track.
- **Rotation:** Videos that carry rotation metadata (recorded by a phone
  camera) may be recorded sideways in Chrome. Converting such a video first
  (see the HEVC note above) bakes the rotation in and it records upright.
- **Privacy:** No servers, no analytics, no cookies – the app runs fully
  offline.
