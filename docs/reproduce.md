# Reproduce this setup

You need your own legally obtained games and system files (BIOS,
firmware, keys) for every system you emulate. This guide covers the
software arrangement only.

## 1. Front end
1. Install Playnite and the Aniki ReMake theme (fullscreen theme).
2. Set Playnite to start in fullscreen, Aniki in Default layout
   (highlighted game + cover row), background image enabled.
3. Create one library folder per platform and import each platform
   with its emulator profile.
4. Store covers/backgrounds inside the Playnite library. Never
   register artwork by absolute path to a working folder.

## 2. Emulators
Install one emulator per system (see the table in the README).
For each one, before tuning anything:
1. Launch it once and let it generate its own config.
2. Confirm where that config actually lives (AppData, next to the
   executable, known folders, registry) — do not assume.
3. Keep emulator data out of cloud-synced folders, and out of
   package-manager folders that an upgrade can replace.

## 3. Tune with the audit method
For each emulator, in order:
1. Renderer: Vulkan where it is the recommended NVIDIA path,
   otherwise the emulator's reference backend.
2. Internal resolution matched to your panel (1080p here), not past
   it. Anisotropic filtering 8x-16x is effectively free.
3. VSync on for a 60 Hz panel; shader caches on; async/hybrid shader
   compilation where available.
4. No aggressive speed hacks globally. Per-game overrides only.
5. Back up the config with a dated suffix before editing, then
   re-read the file to verify what you wrote.
6. Confirm fluency by playing. Do not publish FPS numbers you did
   not measure.

Per-emulator values used here: [performance.md](performance.md).
Templates: [`../config/`](../config/).

## 4. Original-Xbox launcher (optional)
If your Xbox library is archived as `.7z` HDD-ready folders:
1. Install xemu, 7-Zip, and extract-xiso.
2. Copy `scripts/open-xbox.ps1` somewhere stable and adjust its
   parameters (defaults are generic; see the header of the script).
3. In Playnite, make the xemu profile a custom profile that runs:
   `powershell -ExecutionPolicy Bypass -File open-xbox.ps1 -ImagePath "{ImagePath}"`
   with supported extensions `7z, iso, xiso`.
4. First launch of each game extracts and converts (about a minute
   for a typical title here); later launches use the cache. The
   cache is size-capped and only ever prunes images it generated.

## 5. Controller
One wired Xbox 360 pad drives everything. Map buttons by the labels
on the pad (A=A, B=B, X=X, Y=Y) in every emulator, triggers to
ZL/ZR or LT/RT as the system expects, Back/Start to minus/plus.
Re-check the Player 1 assignment after any emulator regenerates its
config.
