# Troubleshooting — real failures, real fixes

Every entry below actually happened during this build.

## The theme vanished and the library looked stock
Playnite had crashed during startup and relaunched in **Safe Mode**,
which forces the default theme and disables extensions. The Aniki
configuration was intact on disk the whole time. Fix: relaunch and
answer **No** to the safe-mode prompt. Lesson: check for safe mode
before assuming configuration was lost.

## All the cover art disappeared
Cover/background files had been registered in the library database as
absolute paths to a working folder instead of being copied inside the
library. A later disk cleanup deleted that folder as a temporary.
Fix: re-download and store images inside the library
(`library/files/<game-id>/`), then verify every reference resolves.
Lesson: a working folder is only deletable after checking that no
database reference points into it.

## Settings rejected on first launch (PCSX2)
"Settings failed to load, or are the incorrect version." A hand-seeded
config lacked `SettingsVersion`, so the emulator rejected the whole
file. Fix: let the emulator generate its own complete default config
once, then re-apply tuned values line by line on top of it.
Lesson: never hand-write a partial config for an emulator that
version-checks its settings; seed values into a generated file.

## Config in the wrong folder (several emulators)
Pre-seeded configs sat in a literal `Documents` folder while the
Windows known folder pointed elsewhere (cloud-synced), and other
emulators resolve config from AppData, next to the executable, or
from a registry path. The values simply never took effect. Fix:
determine each emulator's real config directory from its documented
behavior and the installed build, seed there, and verify by
re-reading. Also keep emulator data out of cloud-synced folders —
sync can stall or stutter a running game.

## "Insert a PlayStation / PlayStation 2 disc"
A homebrew multi-game compilation booted through a custom loader that
the real BIOS rejects under slow boot. The disc image was fine; the
launch profile used slow boot. Fix: launch with fast boot
(`-batch -fullscreen -- "<image>"`). Lesson: when a disc is rejected,
check boot mode before suspecting the image.

## Memory card with no free space
The card files existed and were mounted, but had never been
formatted — raw `0xFF` bytes with no Sony header — so the game saw
zero free space. Fix: preserve the unformatted files as backups and
install properly formatted 8 MB card images. Lesson: existence of a
card file is not a formatted card.

## Controller dead in one emulator only
Windows saw the pad fine; the emulator's Player 1 slot had fallen
back to keyboard-only after its config was regenerated. Fix: reassign
the gamepad explicitly, with buttons mapped by the labels printed on
the pad (A=A, B=B, X=X, Y=Y) rather than the original console's
physical positions. Lesson: after any config regeneration, re-check
input assignment before debugging drivers.

## Xbox games asking to insert the disc
The library passed `.7z` archives straight to xemu, which only
mounts disc images. Fix: the launcher script in this repo — extract
once, build an XISO, cache it under a size cap, launch from cache.
Lesson: the front end will happily hand an emulator a file it cannot
open; bridge formats in the launch profile, not by hand.

## Firmware copied but not recognized (Ryujinx)
System files copied flat into the registered-contents folder were
ignored; the emulator expects one subfolder per content ID. Fix:
reorganize into per-ID folders, byte-identical. Lesson: directory
layout is part of the format.
