# Uncharted 4 — PS4 Pro 60 FPS | Checkerboard Performance Edition

**v2.0 · GoldHEN · CUSA00341 · Update 01.33**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An unofficial performance modification for Uncharted 4: A Thief's End on PS4 Pro. It automatically selects the game's existing 1080p checkerboard rendering mode, unlocks the frame rate and requests triple buffering. No developer menu interaction is required.

**[Download CUSA00341.xml](https://raw.githubusercontent.com/BigDyno/Uncharted4-PS4-Pro-60FPS/main/CUSA00341.xml)** (save as `CUSA00341.xml`).

## Compatibility

| Requirement | Tested configuration |
| --- | --- |
| Console | Physical PS4 Pro |
| Game | Uncharted 4: A Thief's End, single-player |
| Title ID | CUSA00341 |
| App version | 01.33 |
| Executable | eboot.bin |
| Patch loader | GoldHEN game patches |

Other regions, versions, consoles and multiplayer are not validated. Firmware and loader versions were not recorded during initial testing.

## Performance and limitations

- Original single-player target: 30 FPS.
- Patched gameplay: reported near 60 FPS and noticeably smoother on one physical PS4 Pro, with occasional drops in busy scenes.
- Rendering target: 1920 × 1080 using the game's existing checkerboard mode.
- Known issue: intermittent camera-dependent black shadow patches on some terrain. See [KNOWN-ISSUES.md](KNOWN-ISSUES.md).

These are qualitative console observations, not a comprehensive benchmark or guarantee of locked 60 FPS. Independent frame-time and internal-resolution measurements have not been performed.

## Installation

1. Confirm the title ID and installed game update match the compatibility table.
2. Completely close the game.
3. Back up any existing `CUSA00341.xml` and disable older patches.
4. Download the XML and copy it to `/data/GoldHEN/patches/xml/` on your PS4 using FTP or your preferred file manager.
5. In your compatible patch manager, enable game patches and select **Pro - 1080p Checkerboard + Uncapped FPS**.
6. Launch the game. Use GoldHEN's FPS display if desired.

Enable only one performance preset at a time. Presets write overlapping memory addresses. Automatic patch database updates may overwrite local XML files.

To revert, close the game, disable the preset and restore the backed-up XML if needed. The modification is a runtime patch; the game executable is not replaced. If the game hangs or crashes, disable the patch before relaunching.

## Included presets

| Preset | Purpose |
| --- | --- |
| Pro - 1080p Checkerboard + Uncapped FPS | Recommended v2.0 configuration |
| Pro - 1080p Checkerboard (Diagnostic) | Checkerboard mode without FPS or buffering overrides |
| Pro - Base Mode + Uncapped FPS (Fallback) | Native Base Mode; avoids observed checkerboard terrain artifacts at the cost of performance |
| Diagnostic - FPS Unlock + Triple Buffering | FPS and buffering overrides without forcing a resolution mode |

## Implementation

The main preset uses three byte writes: a rendering-mode selector, a frame-lock initialization change and a buffering override. It does not replace resolution tables, force unsupported dimensions or use the half-resolution debug flag. See [CUSA00341.xml](CUSA00341.xml) for the exact instructions.

The public XML preserves all four custom v2.0 presets and their memory writes. Metadata has been updated for publication. Unrelated upstream intro, developer-menu and multiplayer patches are intentionally not included; obtain those from their original project if needed. Back up your existing XML before replacing it.

## Credits and status

- [illusion / PS-Game-Patch](https://github.com/illusionyy/PS-Game-Patch) — prior PlayStation patch research and inspiration for frame-rate and buffering modifications.
- BigDyno — this v01.33 adaptation, iterative console testing and checkerboard performance configuration, developed with AI-assisted analysis.

This is an independent, unofficial project, not an official Illusion, Naughty Dog, Sony or GoldHEN release. No game executable, game assets or firmware are distributed.

## License

Original project contributions, including original patch modifications and documentation, are licensed under the [MIT License](LICENSE) to the extent BigDyno holds the relevant rights. Third-party material and rights are not granted under this license.

The upstream PS-Game-Patch repository does not declare a license as of December 11, 2026. Attribution does not establish redistribution or relicensing permission. Any third-party material incorporated into a future contribution must have its own applicable permission. No rights to the game, its executable, assets, trademarks, or other third-party software are granted.

See the [changelog](CHANGELOG.md) and [contribution guide](CONTRIBUTING.md).
