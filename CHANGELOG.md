# Changelog

All notable changes to **Meta Assembled** are documented here.

The public downloads repo ([meta-assembled-downloads](https://github.com/martijnmichel/meta-assembled-downloads)) mirrors this file on each publish.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)-inspired, versioned with repo-root `VERSION`.

## [0.3.0] — 2026-12-17

### Added

- Playable freeplay vs bots and deck builder / browser foundations for the first MVP.
- macOS standalone build path (`scripts/build-macos.sh`, Meta Assembled → Build menu).
- Auto-semver via root `VERSION` + sync/bump scripts.

### Changed

- Product name: **Meta Assembled**. Code namespaces use `MetaAssembled`.

## [Unreleased]

### Added

- GitHub Actions GameCI pipeline for Windows + macOS builds and publish to `meta-assembled-downloads`.
- Windows standalone build path (`scripts/build-windows.sh`, Meta Assembled → Build menu).
- Main menu **Quit** for desktop builds.

### Changed

- GameCI: Universal macOS zip + Windows multi-arch in one Editor session; Library cache; dispatch toggles (faster publishes).
- Mac / Windows player icons: full Standalone size set (incl. 256–1024) applied at build time.
- Turrets cost more and deal less DEF-FIRE / thinner hull (no longer a cheap wall).
- Card faces: natural description primary; mechanical action / combat line secondary.
- Rules guide (game + web): prose-first sections with a short Actions list under each.
