<h1 align="center">Heavyocity Scoring Guitars 2 - Cinematic Guitar Sample Library on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0969da?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Heavyocity Scoring Guitars 2 - cinematic guitar library, scoring guitars, twelve-string multis, palm-muted pulses, game audio</i></p>

<p align="center"><img src="./assets/cover.png" alt="Heavyocity Scoring Guitars 2 on Windows, reference page banner" width="100%"></p>

<h2 align="center">Download for Windows 10/11</h2>

<p align="center">
  <a href="https://wijayaana05.github.io/heavyocity-scoring-guitars-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a twelve-string layered multis patch in the Pulse browser folder with per-layer pan and octave offsets.
* Fixed a note-off hang in the Hits engine when switching articulations during a sustained palm mute.
* Improved disk streaming so cold-loading a 12-player multis kit peaks roughly 30 percent lower in RAM.
* Removed the legacy 32-bit VST2 wrapper from the installer package.
* Updated the sample content manifest to v4 and rebuilt the preview cache on first launch.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-18 | Twelve-string pulse multis, lower RAM streaming, preview cache rebuild |
| 2026.1 | 2026-01-27 | Articulation keyswitch editor, fixes for hit tails, new pad morphs |
| 2025.4 | 2025-11-11 | Expanded evolving pads, faster kit browser, corrected tuning offsets |
| 2025.3 | 2025-09-02 | Palm-mute round robin pass, installer cleanup, crash fix on close |
| 2025.2 | 2025-07-15 | Multis recall fixes, VST3 scan stability, revised factory presets |

## Core features

* Delivers layered six-string and twelve-string multis with independent articulation slots.
* Includes a palm-muted pulse engine with tempo-synced rhythmic patterns and per-step accents.
* Provides evolving pad and texture layers built from processed guitar sustains.
* Ships an accent and hit engine with velocity-mapped triggers and round robin variation.
* Maps articulations to keyswitches, MIDI CC, and the on-screen articulation editor.
* Supports saving and recalling user multis and single-articulation patches.
* Streams sample content from disk with a configurable cache and preview database.
* Runs as a VST3, AAX, and standalone instrument host on Windows 10 and 11.
​
## Migration from previous versions

Version 2026.2 moves sample content to manifest v4 and drops the legacy 32-bit VST2 wrapper, so project templates that referenced the VST2 path need the new VST3 instance reinserted and their multis re-selected. User multis and presets stay in the same Windows folder, but the preview cache is rebuilt once on first launch, so expect a longer initial load after upgrading.
​
Before upgrading, copy your user multis and presets folder to a separate backup location, then run the 2026.2 installer and point it at the same content directory. Launch the standalone host once to let the manifest and preview cache rebuild, then reopen your DAW projects and re-scan plugins if the VST3 path changed. If you need to roll back, restore the backed-up user folder and reinstall the previous version.
​
## FAQ

### Does 2026.2 still load my saved multis from 2025.x?
Yes. Multis saved in the 2025 line open in 2026.2 after the manifest rebuild completes, though any slot that referenced the removed 32-bit VST2 wrapper must be reassigned to VST3.

### Why is the first launch after updating slower than usual?
The preview database and sample manifest v4 are rebuilt once against your content directory. Subsequent launches return to normal load times unless the content folder is moved.

### Can I keep two versions installed side by side?
Only if they use separate content directories. Both versions read the same user preset folder by default, so set a distinct content path for the older build before installing 2026.2.

### Where do the palm-muted pulse patterns store their tempo sync settings?
They live with the multis patch rather than globally. Editing a pattern saves in the preset, and the host tempo or manual BPM override is stored alongside it.

## Notes
​
Heavyocity Scoring Guitars 2 is a product of Heavyocity Media. Windows, VST3, and AAX are trademarks of their respective owners. Sample content and factory presets are licensed for use in music production and may not be redistributed.

<!-- m:0f28b9dc2c -->

