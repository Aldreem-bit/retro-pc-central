# Scripts

## open-xbox.ps1

Original-Xbox launcher for Playnite + xemu. Extracts a `.7z`
HDD-ready archive once, builds an XISO with extract-xiso, caches it
under a size cap (default 80 GB, oldest generated images pruned
first), and launches xemu fullscreen. ISO/XISO files open directly.
Source archives are never moved or deleted.

Parameters: `-ImagePath` (required), `-XemuExe`, `-ExtractXisoExe`,
`-CacheDir`, `-CacheMaxGB`, `-PrepareOnly`. Without explicit paths it
looks for the tools on `PATH`, next to the script, and in the usual
per-user install locations.

Changes from the private original this was generalized from:
hardcoded machine paths became parameters with generic defaults,
tool discovery was added, messages were translated to English, and
the log now lives next to the script. The conversion, caching, and
pruning logic is unchanged.
