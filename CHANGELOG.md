# Changelog

All notable changes to **Meta Assembled** are documented here.

The public downloads repo ([meta-assembled-downloads](https://github.com/martijnmichel/meta-assembled-downloads)) mirrors this file on each publish.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)-inspired, versioned with repo-root `VERSION`.

## [Unreleased]

### Added

- Public card pages, with filters and a page for each card.
- Sideways starfield warp when moving between pages.

### Changed

- Homepage copy names the game as a sci-fi strategy card game and a space strategy card game, with Steam and itch links.

## [0.5.0] — 2026-12-21

### Added

- Deck Forge and match setup with race portraits, a start belt, and a required raid ship.
- Main menu card-library check. A match will not start with an outdated or invalid deck.
- Homepage card marquees, and a devlog on card library revisions.

### Changed

- Published card catalog revision with rebalanced cards.
- Deck, forge, and match screens use the updated panel chrome.
- The game downloads a newer published card pack when the library hash changes.
- Product identifiers use Meta Assembled. Older Helion save names still load.

## [0.4.0] — 2026-12-20

### Added

- Windows demo builds, and a Quit button on the main menu.
- Public card library on the site. The game downloads the published card pack at boot, with an offline fallback.
- Download changelog on the site.

### Changed

- Turrets cost more and deal less DEF-FIRE, with a thinner hull.
- Card faces lead with the card text. The rules guide leads with prose, then a short action list.
- Mac and Windows builds use the full app icon set.

## [0.3.0] — 2026-12-17

### Added

- Playable freeplay vs bots and deck builder / browser foundations for the first MVP.
- macOS standalone build path (`scripts/build-macos.sh`, Meta Assembled → Build menu).
- Auto-semver via root `VERSION` + sync/bump scripts.

### Changed

- Product name: **Meta Assembled**. Code namespaces use `MetaAssembled`.
