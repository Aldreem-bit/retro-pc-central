# Architecture

## Layers

1. **Front end** — Playnite in fullscreen mode with the Aniki ReMake
   theme (Default layout): highlighted game over its gameplay
   background, cover row at the bottom, per-console filters on the
   controller triggers. The PC boots into this screen; from the couch
   it behaves like a single console.
2. **Library** — one folder per platform, covers and backgrounds
   stored inside the Playnite library itself (never as absolute paths
   to a working folder — see troubleshooting).
3. **Emulators** — one per system, each with its own real config
   directory discovered and verified (see performance notes).
4. **Launcher glue** — where an emulator cannot open the archived
   format directly, a small script bridges it. The only custom code
   in this project is the original-Xbox launcher
   (`scripts/open-xbox.ps1`): `.7z` archive in, cached XISO out,
   xemu launched fullscreen.
5. **Controller** — a single wired Xbox 360 pad for everything.
   Button mapping follows the labels printed on the pad (A=A, B=B,
   X=X, Y=Y), not the physical positions of the original console.

## Design rules

- **Backup before editing.** Every config change leaves a dated
  backup next to the original file. Reverting is copying one file.
- **Verify by re-reading.** A setting only counts as applied after
  the file is read back (and, where possible, after a boot log
  confirms it).
- **Global settings stay safe.** Anything that can break a specific
  title (speed hacks, readbacks, widescreen patches) is per-game,
  never global.
- **No FPS claims without measurement.** Configuration values are
  documented as configuration; fluency is confirmed by playing.
- **Originals are untouchable.** Archives and source files are never
  moved, renamed, or deleted by automation; derived files live in a
  separate, size-capped cache.
