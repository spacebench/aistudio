# Versions

The notes shown on the Releases page.

## 0.1.2 (2026-12-23)

- macOS: splitting songs and turning tracks into notes work. The window has a normal title bar, whose buttons no longer
  cover the caption field. Tried by hand on Apple silicon; thanks to pandodavinci.
- macOS still refuses to open the unsigned download at first: `READ ME FIRST.txt` gives the command that allows it.
- Small windows: buttons and sliders of the editor, sound, effects, export and game panels are no longer cut off.
- Security: Studio refuses requests from web pages open in your browser.
- Linux: built for older systems too, from glibc 2.39 (Ubuntu 24.04) on.
- Export: the folder dialog starts in the nearest folder that exists.

## 0.1.1 (2026-12-22)

- Playback: no bursts from muted tracks, the same sound on every audio device, loops up to the very end of a song.
- Changes that could not be saved are kept and sent again.
- The server stops at once, also with an agent connected.
- Many smaller fixes to undo, export, arranging and cancelling.

## 0.1.0 (2026-12-22)

The first version: generate or import songs, split them into tracks, edit notes and sounds, mix, arrange and export, in
the app or with an AI agent.

- Download, unpack, start `studio-gui`. The first song downloads about 9 GB.
- Used on Linux with an NVIDIA card. Windows and macOS are built and tested automatically, but nobody has used them by
  hand yet.
