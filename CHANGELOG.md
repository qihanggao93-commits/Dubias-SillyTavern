# Changelog

## 0.2.2

- Updated the bundled Dubias reference database from upstream commit `cf93e0b`.
- Reference bank now contains 89 models (added `kimi-k3.2-flash`) with build timestamp `2026-12-22T07:32:45.044Z`.
- Replaced `data/shared_detector.bin` with the matching upstream detector artifact.

## 0.2.1

- Added the upstream MIT license (`LICENSE`) with the original copyright notice.
- Added `NOTICE.md` with upstream attribution, the SillyTavern extension source credit, the scope of community modifications, and the upstream result disclaimer.
- Added the MIT license field to `manifest.json` and linked the license and notices from the README.

## 0.2.0

- Rebuilt the settings panel with SillyTavern's native `inline-drawer`; click (or press Enter/Space) to collapse and expand.
- Reorganized the action row and status area so narrow sidebars no longer squeeze button labels into vertical text.
- Added a compact header state badge and clearer progress text for each of the three detection questions.
- Restyled results with a clearer hierarchy, candidate ranking rows and probability bars, and compact per-question diagnostics.
- Packaged the extension root for direct GitHub repository import, with `manifest.json` at the top level and no installer scripts.
