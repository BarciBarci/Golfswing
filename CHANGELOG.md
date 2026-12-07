# Changelog

All notable changes to this project are documented in this file.

The current version is defined in `app.js` (`APP_VERSION`) and shown in the
footer of the app. When releasing: bump `APP_VERSION` here and in `app.js`,
then create a git tag `vX.Y.Z`.

## [1.2.1] – 2026-12-07

### Fixed
- **Video export speed:** the burned-in overlay video now plays back at the
  **Speed** setting instead of always real time. At 0.25× the saved clip is
  ~4× longer and shows the swing in slow motion (the recording takes that
  long, too); at 1× it is real time. The Speed controls are locked while
  exporting so the rate cannot change mid-recording.

## [1.2.0] – 2026-12-07 – “David Edition”

### Added
- **Video export with burned-in overlays** – new **“🎬 Save video”** button next
  to “💾 Save .glf”: records the trimmed range once in real time and saves the
  lines and circles painted directly into the picture as a regular video file
  (WebM in Chrome/Firefox, MP4 in Safari). Per-overlay time windows and
  visibility are respected, a progress indicator is shown, and both export
  buttons are disabled while the recording runs. The exported video keeps the
  **native resolution of the trimmed video** (no downscaling); the actual size
  produced by the browser/OS encoder is verified after saving and shown in the
  status line. If a device cannot allocate the native-size canvas, the export
  refuses instead of silently exporting a smaller video.
- The release is named **David Edition** and shows that badge in the header.

## [1.1.0] – 2026-10-19

### Fixed
- **iOS Safari:** after loading a video no picture was shown, and dragging the
  timeline did not update the frame. iOS Safari only renders video frames after
  the video has played once – the video is now primed with a muted play/pause,
  so the first frame and every seek are visible.

### Added
- **iOS Safari:** saving a trimmed video now falls back to capturing a small
  canvas that draws the video (Safari has no `HTMLMediaElement.captureStream()`).
- **Phones:** the line/circle toolbar moves below the video instead of covering
  it; the stage height adapts accordingly.
- The app version is displayed in the footer and maintained in `app.js`.

## [1.0.0] – 2026-08-24

### Added
- First stable release: trim the video, slow motion (0.1×–1×), single-frame
  stepping, lines and circles with colors/stroke width/time windows, `.glf`
  project files, installable PWA with offline support.

### Fixed
- Recording in Firefox and Chrome (video-only codec strings).
- HEVC/H.265 videos show a clear message and conversion hint.
- Videos with infinite/unknown duration (broken WebM metadata) no longer
  freeze the page.
