# Performance audit — 2026-12-25

Hardware: i7-8700, 40 GB RAM, RTX 2060, 1920x1080 @ 60 Hz, Windows 11.
Target: 1080p, fluency and stability, no aggressive hacks.
**19 audited · 11 adjusted · 6 already optimal · 2 audit-only.**
No FPS was measured; values below are configuration, verified by
re-reading each file after editing.

## Adjusted

### PCSX2 2.8.2 (PS2)
Had never been launched; a pre-seeded config sat in a folder the
emulator never reads, with invalid keys. Seeded into the real config
directory: Vulkan renderer, 3x upscale, 8x anisotropy, VSync on,
full texture preloading, basic blending, MTVU, fastmem, patches on,
FXAA off (it only blurs at 3x), widescreen/no-interlacing left
per-game. Bottleneck: single-thread CPU; GPU only in heavy
blending/fillrate titles at 3x — drop to 2.5x/2x per game if needed.

### PPSSPP 2.0.2 (PSP)
Had never been launched; saves would have landed inside the package
manager's folder, at risk on upgrade. Memstick pinned to a stable
folder via `installed.txt`. Vulkan, 4x internal resolution
(1920x1088), 16x anisotropy, VSync, fullscreen, JIT, frame skip off.

### Dolphin (GameCube/Wii)
Had never been launched; config seeded into the real AppData folder:
Vulkan, 3x internal resolution (1080p), MSAA 2, 16x anisotropy,
VSync in the correct section, hybrid ubershaders with
compile-before-start, dual-core CPU thread, HLE DSP.
Declared trade-off: hybrid ubershaders + Vulkan on NVIDIA can still
stutter on some drivers; fallbacks are specialized shaders with
compile-before-start, or the D3D12 backend with hybrid ubershaders.

### Vita3K (PS Vita)
The real find of the audit: the Vulkan **validation layer was on** —
a debug tool adding CPU overhead and stutter to every frame. Turned
off. Everything else was already right: Vulkan, 2x resolution,
VSync, AF 16, async pipeline compilation, shader/texture caches.

### RPCS3 (PS3)
Already Vulkan at 720p x 150% = exactly 1080p with VSync.
One change: anisotropic filter override 4 -> 16 (free sharpness on
this GPU). SPU/thread/readback settings deliberately left per-game.

### xemu (Xbox original)
Was rendering 480p at 1x and stretching it to 1080p. Set
`surface_scale = 2` (480p -> 1280x960 internal). Renderer kept on
OpenGL on purpose: it is the path that already works, compatibility
is highest, and the bottleneck is CPU translation, not the GPU.
Vulkan and 3x scale are optional per-game tests, not defaults.

### Xenia Canary (Xbox 360)
Already 2x draw resolution, VSync, async shader compilation.
Adjusted: forced AF 8x, texture cache limits doubled
(soft 384->768 MB, hard 768->1536 MB) — the defaults target weak
GPUs; with 6 GB of VRAM, evicting textures early only causes
re-upload stutter. If a heavy title struggles, lower draw resolution
per game, not globally.

### RetroArch 1.22.2
Video driver `glcore -> vulkan` (lower latency on NVIDIA; slang
shaders remain compatible), audio latency 64 -> 32 ms. Run-ahead and
preemptive frames deliberately **not** enabled globally — they can
break determinism per core; enable per core if wanted. Caveats: the
melonDS core falls back to software rendering under Vulkan (this CPU
handles DS in software), and if audio crackles, revert latency to 64.

### MAME
Already bgfx/Vulkan at 1080p with VSync and no frame skipping.
One change: `lowlatency 0 -> 1`. `syncrefresh` kept with VSync for
smooth scrolling on a 60 Hz panel, at the declared cost of ~57 Hz
games running slightly fast; disable per game if it bothers you.

### DOSBox Staging
Output `texture -> opengl` in both config copies: the configured
sharp shader only acts on OpenGL output, so it had been inactive.
`cpu_cycles = max` kept for late DOS; speed-sensitive older games
get per-game cycle limits.

### WinUAE (Amiga)
The curated default config lived in a folder WinUAE never searches
(the registry pointed elsewhere, and that folder was empty). Copied
to the real configuration path, GPU filter enabled
(`gfx_filter = direct3d`, autoscale standard). PAL 50 Hz judder on a
60 Hz panel is declared, not forced around without a display test.

## Already optimal (audited, zero edits)

- **DuckStation (PS1)** — Vulkan, 4x, MSAA 2, VSync, optimal frame
  pacing, true-color dithering, bilinear textures with nearest
  sprites. PGXP deliberately off: it fixes geometry jitter but costs
  CPU and artifacts in part of the catalog; per-game aesthetic choice.
- **Cemu 2.6 (Wii U)** — Vulkan, VSync, async shader compile already
  on. Upscale to 1080p is per-game via graphic packs, not global.
- **Flycast (Dreamcast)** — 4x internal resolution, threaded
  rendering, VSync, AF 8. Already past the 1080p target.
- **Azahar (3DS)** — OpenGL (the reference-compatibility path on
  NVIDIA), 4x resolution, async shader compilation, disk shader
  cache, CPU/GPU JIT. Switching to Vulkan would force a shader
  cache rebuild for no expected gain here.
- **melonDS (DS)** — OpenGL 4x, better polygons, hi-res coordinates,
  JIT with all optimizations. Exactly the recommended profile.
- **ScummVM** — OpenGL, filtering, VSync, aspect-correct stretch.
  2D point-and-click has no bottleneck to fix.

## Audit-only

- **Ryujinx (Switch)** — graphics already near-optimal for 1080p:
  Vulkan, docked mode at native 1080p, shader cache and PPTC on,
  macro HLE, fastest memory manager mode. VSync off is the one
  non-default: lower latency, possible tearing on 60 Hz. Enable it
  only if tearing actually appears. Raising resolution scale is not
  recommended on this CPU for demanding titles.
- **shadPS4 (PS4)** — never executed, no config exists yet. Creating
  a partial config by hand before the first run generates the full
  one is risk without benefit; defaults are already Vulkan + VSync.

## The pattern

Most of the wins were not settings. They were **paths**: emulators
never launched, configs seeded where the emulator never looks,
known-folder redirection sending data into cloud-synced folders,
package-manager directories that disappear on upgrade. Audit the
real config location first; tune second.
