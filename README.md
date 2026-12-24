# Relink Upscaler: comparison images

An interactive page that compares every upscaler, quality level and DLSS model in Relink Upscaler, the DLSS / FSR / XeSS mod for Granblue Fantasy: Relink.

| | |
|---|---|
| **Game** | Granblue Fantasy: Relink (Steam, build 26700131) |
| **Mod version** | 20.4 (release build, before publication) |
| **Status** | Maintained |
| **Author** | convoyflare |
| **Download** | [Nexus Mods page](https://www.nexusmods.com/granbluefantasyrelink/mods/909) |

> **Unofficial fan project.** This repository contains no original game files or executables. You need your own legitimate copy of the game.

## Overview

**Open the page:** https://convoyflare.github.io/gbf-relink-upscaler-compare/

- 45 screenshots of the same moment in the game, one per setting: the game's own anti-aliasing (TAA) and upscaling, NVIDIA DLSS at every quality level with each of its six model presets, AMD FSR 3.1.6 (AMD's runtime, what the mod uses on Windows on this card) and Intel XeSS 2 at every level.
- Pick any two, drag the divider between them, zoom in to the pixel. The arrow keys and the Play button step through every setting.
- The mod itself, its source code and its documentation are in [gbf-relink-upscaler](https://github.com/convoyflare/gbf-relink-upscaler).

## Versions and features

| Setting | Images |
|---|---|
| Game TAA | native, and the game's own upscaling at 67, 58, 50 and 33 % |
| NVIDIA DLSS | DLAA, Quality, Balanced, Performance, Ultra Performance, each with CNN E and F, Transformer K and J, Transformer 2 M and L |
| AMD FSR 3.1.6 (AMD's runtime) | Native AA, Quality, Balanced, Performance, Ultra Performance |
| Intel XeSS 2 (2.0.2) | Native AA, Ultra Quality, Quality, Balanced, Ultra Performance (the names the mod's menu uses) |

## Requirements

- A current web browser. The images are about 1 MB each and load as you pick them.

## Installation

Not applicable: this is a web page. Open the link above.

**Steam Deck / Linux:** the page works in any current browser. Not tested.

## Uninstallation

Not applicable.

## Compatibility and known limitations

- **Tested on:** the page was checked in one Chromium-based browser on Windows 11. Anything not listed is untested.
- **Conflicts with:** not applicable.
- **Game updates:** not applicable; the images show the game as it was when they were captured.
- **Capture:** all 45 images were taken in one run of 2 minutes 42 seconds on one PC (Windows 11, NVIDIA GeForce RTX 5070 Ti, driver 621.01, 3840 x 2160), in Seedhollow, in the game's Photo Mode, with the mod's Ctrl+F8 key. The mod's camera check found no movement between the images. DLSS and XeSS sharpening off, the mod's texture detail fix (mip bias) on, the game's own texture filtering. The images are WebP at quality 90, so the finest detail is slightly softer than on screen.
- **What ran for each image** comes from the list the mod writes during the capture (`all__index.txt`): the render size, and the upscaler's own report of its model and preset, FSR version and XeSS setting. Every DLSS image ran the preset in its name. The NVIDIA app's DLSS override was off (the driver reported none).
- **Render sizes** shown on the page are those reported values, not calculations. The game's own upscaling uses whole percentages, so its sizes differ a little from the upscalers' (for example 2572 x 1446 at 67 %, against 2560 x 1440 for DLSS Quality).
- **FSR:** AMD's runtime offered FSR 3.1.6 on this NVIDIA card. FSR 4 needs a supported Radeon card and is not shown. Steam Deck and Linux use the mod's built-in FSR 3.1.4, which is not shown either.
- **XeSS level names** are the ones the mod's menu uses; each XeSS image also shows the setting Intel's library actually ran. For the menu's Quality (2258 x 1270) that was "Balanced": Intel's minimum input for its Quality setting at 4K is 2259 x 1271, and the mod (v20.4) rounded the render size down to an even number, one pixel short. The next mod version rounds XeSS sizes up, so that level runs Intel's Quality.

## Support

This page is provided as is. Fixes are made when time allows. Updates for future game patches are not guaranteed.

Report problems on the [Nexus Mods page](https://www.nexusmods.com/granbluefantasyrelink/mods/909). Say which browser you use and what you saw. GitHub issues are not monitored.

## How this was made

**AI-assisted.** The page and the script that builds it were written with an AI coding assistant (Claude, Anthropic). It was directed, reviewed and tested by convoyflare. The screenshots come straight from the game through the mod; they are not edited.

## Building from source

The page is built by `tools/compare_viewer.py` in the [mod's repository](https://github.com/convoyflare/gbf-relink-upscaler) (Python 3 with Pillow) from the PNG files the mod's screenshot key writes into `relink_shots` in your game folder:

1. In the mod's menu, choose a **Screenshot key** on the Menu / Language tab (up to v22.0 it is always F8).
2. In the game, open Photo Mode (Esc, then Tab), frame the view, and press Ctrl and that key. Wait about 3 minutes.
3. Run `python tools/compare_viewer.py "<game folder>\relink_shots" <output folder>`.

The tools read your own installed game's output and never ship its files.

## Repository layout

| Path | Contents |
|---|---|
| `index.html` | the comparison page |
| `img/` | the 45 screenshots (WebP) |
| `.nojekyll` | serve the files as they are on GitHub Pages |

## License

© 2026 convoyflare. The mod's own code and text is released under the [MIT License](LICENSE.txt): you may use, change and share it, **as long as the copyright notice and credit to convoyflare are kept**. Every convoyflare project uses MIT.

The license covers only convoyflare's own work. Game content and third-party components stay under their owners' terms. The screenshots show Granblue Fantasy: Relink and remain subject to its owners' rights.

## Credits

- NVIDIA DLSS (NVIDIA Corporation), AMD FidelityFX Super Resolution (Advanced Micro Devices), Intel XeSS (Intel Corporation), as used by the mod.
- [Pillow](https://python-pillow.org/) for the image conversion.

## Legal notice

Granblue Fantasy: Relink and all related content belong to Cygames, Inc. and its licensors. NVIDIA and DLSS are trademarks of NVIDIA Corporation; AMD, FidelityFX and FSR are trademarks of Advanced Micro Devices, Inc.; Intel and XeSS are trademarks of Intel Corporation. This is an unofficial, non-commercial fan project. It is not affiliated with, endorsed by or sponsored by Cygames, NVIDIA, AMD or Intel.

- It contains no original game files or executables, only screenshots of the game captured by convoyflare.
- This mod is free. convoyflare does not sell it or accept payment for it.
- It is provided as is, without warranty of any kind, and convoyflare is not liable for any claim or damage arising from its use. Use it at your own risk.
- If a rights holder asks for its removal, it will be taken down. Rights holders can make contact through the [Nexus Mods page](https://www.nexusmods.com/granbluefantasyrelink/mods/909).

**Official sources:** this GitHub repository and the [Nexus Mods page](https://www.nexusmods.com/granbluefantasyrelink/mods/909) are the only official sources. Copies published anywhere else are not by convoyflare.
