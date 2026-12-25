# Retro PC Central

Turning an aging desktop PC into a single, couch-friendly console for
revisiting the games that shaped my childhood and teenage years.

The front end is [Playnite](https://playnite.link/) with the Aniki ReMake
theme: it boots straight into fullscreen, dark and minimal, with the
selected game highlighted over its own gameplay background, a cover row
along the bottom, and per-console filters navigable with a controller.
Behind the library there is one emulator per system, each audited and
tuned for this specific hardware.

![Home screen](assets/01-home.png)

![Library with a highlighted game](assets/02-library.png)

![A game running](assets/03-game-running.png)

## Hardware

Deliberately modest and old — the interesting part of the project was
extracting the best possible performance without replacing any part:

- Intel Core i7-8700 (2017, 6 cores / 12 threads)
- 40 GB RAM
- NVIDIA GeForce RTX 2060 (6 GB)
- 1920x1080 @ 60 Hz monitor
- Wired Xbox 360 controller

The recurring bottleneck is not the GPU. Heavy emulation depends on a
single CPU core translating the original console in real time, so most
tuning decisions below are about CPU headroom, shader compilation
stutter, and presentation latency — not raw graphics power.

## Emulators

| System | Emulator | Notes |
|---|---|---|
| PlayStation | DuckStation | Vulkan, 4x internal resolution |
| PlayStation 2 | PCSX2 2.8.2 | Vulkan, 3x upscale, MTVU |
| PSP | PPSSPP 2.0.2 | Vulkan, 4x internal resolution |
| PlayStation 3 | RPCS3 | Vulkan, 720p x 150% = 1080p |
| PS Vita | Vita3K | Vulkan, 2x resolution |
| Xbox (original) | xemu | Custom launcher script, XISO cache |
| Xbox 360 | Xenia Canary | 2x draw resolution, async shaders |
| GameCube / Wii | Dolphin | Vulkan, 3x, hybrid ubershaders |
| Wii U | Cemu 2.6 | Vulkan, async shader compile |
| Nintendo 3DS | Azahar | OpenGL, 4x resolution |
| Nintendo DS | melonDS | OpenGL, 4x scale |
| Nintendo Switch | Ryujinx | Vulkan, docked 1080p |
| Dreamcast | Flycast | 4x internal resolution |
| Arcade | MAME | bgfx/Vulkan, low-latency |
| Multi-system | RetroArch 1.22.2 | Vulkan video driver |
| Point-and-click | ScummVM | OpenGL, aspect-correct |
| DOS | DOSBox Staging | OpenGL output, sharp shader |
| Amiga | WinUAE | Direct3D filter, autoscale |

## Performance decisions

A full audit on 2026-12-25 covered 19 emulators: 11 adjusted, 6 already
optimal, 2 audit-only. No FPS numbers are claimed without measurement;
the values documented here are configuration, verified by re-reading
each file after editing, with dated backups next to every changed file.

Highlights:

- **Vulkan first** where it is the recommended path on NVIDIA
  (PCSX2, PPSSPP, Dolphin, RPCS3, Vita3K, Cemu, Ryujinx, RetroArch).
- **Internal resolution matched to 1080p**, not beyond: PCSX2 3x,
  PPSSPP 4x (1920x1088), RPCS3 720p x 150%, Vita3K 2x, Dolphin 3x.
  Supersampling past the panel costs GPU for no visible gain.
- **Shader stutter treated as a first-class problem**: Dolphin hybrid
  ubershaders with compile-before-start, Cemu/RPCS3/Xenia/Azahar async
  compilation, persistent shader caches everywhere they exist.
- **No aggressive speed hacks globally**: no EE cycle skipping in PCSX2,
  no run-ahead in RetroArch, no frame skipping in PPSSPP. Per-game
  overrides are where those belong.
- **Latency**: RetroArch Vulkan + 32 ms audio, MAME `lowlatency = 1`,
  late input polling, waitable swapchains.
- **The real bug is usually the path**: several emulators had never
  been launched, or their config lived in a folder the emulator never
  reads (known-folder redirection, portable vs. installed layouts,
  package-manager folders that vanish on upgrade). Finding the real
  config directory mattered more than any single setting.

Details per emulator: [docs/performance.md](docs/performance.md).
Real failures and fixes: [docs/troubleshooting.md](docs/troubleshooting.md).

## The Xbox launcher

Original-Xbox games archived as `.7z` (HDD-ready folder layout) cannot
be mounted by xemu, which expects a disc image. `scripts/open-xbox.ps1`
bridges that: on first launch it extracts the archive once, builds an
XISO with extract-xiso, and stores it in a size-capped cache
(80 GB default, oldest generated images pruned first). ISO/XISO files
open directly. Source archives are never moved or deleted.

Measured on this machine: first launch 11 s for a small title, 49 s for
a large one, about a minute for a typical game; subsequent launches go
straight from cache.

## Reproduce it

See [docs/reproduce.md](docs/reproduce.md) for the step-by-step build:
front end, folder layout, emulator selection, the audit method, and the
launcher wiring in Playnite.

Configuration templates with the documented performance values live in
[`config/`](config/). They are examples to adapt, not drop-in files:
paths, BIOS selection, and controller mapping are machine-specific.

## Legal notice

Emulators are legal software. Piracy is a crime. This project only
organizes, for personal use and preservation, games and consoles that
I own. Nothing here replaces buying the original game from its
creators.

This repository contains **no** ROMs, ISOs, BIOS files, encryption
keys, firmware, saves, third-party translation patches, or downloaded
cover art — only my own scripts, documentation, configuration
templates, and screenshots of my own setup. You must supply your own
legally obtained games and system files.

## Background

I wrote about building this setup, including how an AI assistant
connected to my PC over SSH helped diagnose and fix most of the
problems: [LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7542238187704848385/)

## License

MIT — see [LICENSE](LICENSE). The license covers the code and
documentation in this repository only, not any third-party emulator,
theme, or game referenced here.
