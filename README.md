<h1 align="center">Prodad Heroglyph V4 - Broadcast Title and Motion Graphics Software for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0969da?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Prodad Heroglyph V4 - keyframe animation, broadcast titles, 3D motion graphics, text effects, video editor plugins</i></p>

<p align="center"><img src="./assets/cover.png" alt="Prodad Heroglyph V4 on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Open the Setup Guide</h2>

<p align="center">
  <a href="https://aaronteam1989.github.io/prodad-heroglyph-v4/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a path-based text animation editor in the Text Effects panel with per-character offset controls and easing presets.
* Fixed timeline scrubbing lag that appeared on long projects with more than 500 animated objects.
* Improved H.264 and HEVC export speed in the render queue by roughly 18 percent on multi-core CPUs.
* Removed the legacy AVI preview path and the old DirectShow preview driver option from Preferences.
* Updated the bundled plugin bridges for Premiere Pro and Vegas to current host SDK versions.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 4.9.2 | 2026-02-11 | Text path editor, faster H.264 export, timeline lag fix |
| 4.9.0 | 2025-12-03 | 3D extrusion presets, new keyframe interpolation modes, bridge SDK update |
| 4.8.1 | 2025-09-22 | GPU preview stability fixes, project autosave interval controls |
| 4.8.0 | 2025-06-14 | Multi-monitor preview, text style library import, 4K proxy rendering |
| 4.7.3 | 2025-03-05 | Subtitle alignment fix, alpha channel export repair, UI scaling on 4K displays |

## Core features

* Keyframe timeline for animating position, scale, rotation, opacity, and extrusion across objects and text layers.
* 2D and 3D title designer with editable extrusion, bevel, lighting, and shadow parameters.
* Text effect presets with per-character, per-word, and per-line animation modes.
* Nested scene support so animated sequences can be reused inside other Heroglyph scenes.
* Direct plugin bridges for common Windows video editors, with alpha channel output.
* Sequence and image export to AVI, WMV, PNG sequence, and TGA sequence with alpha.
* Style library for saving and reapplying title looks, fonts, colors, and effect stacks.
* Project autosave and rollback history stored alongside the project file.
​
## Migration from previous versions

Version 4 moves settings from the per-user application data folder to a shared Documents location and stores projects in a new container format that cannot be opened by version 3. The legacy AVI preview path and the DirectShow preview driver option are gone, so old preview configurations are not carried over. Version 3 effects that relied on the removed shader fallback are converted to the nearest available effect on first open.

Before installing, open the version 3 Preferences dialog and export your presets, then copy the resulting files plus any custom style libraries to a separate folder. Install version 4, run the first-start migration wizard, and use the Import Presets option to point at that folder. Keep the version 3 project files untouched until you confirm the converted versions open correctly.

## FAQ

### Can I share a Heroglyph scene between two open projects

Scene files can be imported into another project through File > Import Scene, and any animated object inside can be copied with the standard clipboard operations.

### Does the render queue keep running when the application window is minimized

Yes. Queue jobs continue in the background, and the preview monitor does not need to be visible for export to finish.

### Why does my exported alpha channel look solid in one editor but not another

Different editors interpret premultiplied and straight alpha differently. Check the Alpha mode setting in the export dialog and match it to what your editor expects.
​
### How do I revert a project to an earlier autosave

Open the project history panel from the File menu and pick any stored autosave point; the current state is preserved until you close the project.

## Notes

Prodad and Heroglyph are trademarks of their respective owner. All other product names, including Adobe Premiere Pro and Vegas, are trademarks of their respective companies and are referenced here only to describe supported host applications.

<!-- m:52cbfc55ae -->

