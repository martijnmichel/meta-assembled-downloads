# Changelog

All notable changes to **Meta Assembled** are documented here.

The public downloads repo ([meta-assembled-downloads](https://github.com/martijnmichel/meta-assembled-downloads)) mirrors this file on each publish.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)-inspired, versioned with repo-root `VERSION`.

## [Unreleased]

## [0.6.0] — 2026-12-24

### Added

- Retitle the latest devlog around card library revisions.
- Link the card library revisions post to the homepage download section.
- Link Steam and itch and use both strategy card game phrases.
- Put one keyword phrase in each homepage section.
- Add public card pages with filters and detail specs.
- Warp sideways when navigating between pages.
- Add SEO titles and descriptions for promo media.
- Add Steam store header capsule from Remotion cover.
- Add Steam store and library graphical assets.
- Sign and notarize non-Steam Mac and Windows builds.
- Add online Search, invite codes, and match host.
- Add Steam event header post artwork.
- Add Steam event cover artwork.
- Point local debug at the preview Supabase project.
- Add a locked-down live game host deploy.
- Add the Discord invite to the header and footer.
- Open the three builds from the hero button.
- Retain online rows and analytics for a year.
- New effects and cards, plus Pulse type.
- Keep pack minRulesVersion independent of card names.
- Compare candidate catalogs to live play vocabulary.
- Carry minRulesVersion through web card packs.
- Require a game-update confirmation before publishing new catalog vocabulary.
- Warn on Review publish until Game has been updated is checked.
- Show minClientVersion and minRulesVersion on admin revisions.
- Edit starter decks on a separate admin screen.
- Collapse pack compatibility to minRulesVersion.
- Disable online start when live rules need a newer game.
- Editor catalog boot reads local preview.
- Show game rules version on the main menu.
- Store account decks in Postgres.
- Make Deck Bay online only.
- Show match stats on the end overlay.
- Write CHANGELOG.md from commit messages on version bump.

### Changed

- Recapture promo stills and clips.
- Update MetaAssembled.Core.dll.
- Refresh Unity MetaAssembled.Core plugin.
- Describe live-catalog publish confirmation and rules bump.
- Add the 0.6.0 player devlog.
- Shorten the 0.6.0 player devlog.
- Link new 0.6.0 cards from the player devlog.

### Fixed

- Reserve homepage marquee height so the title does not shift.
- Rewrite the card library revisions devlog in plain first person.
- Keep the two strategy card game phrases apart.
- Show stars, nebula, and motion together on refresh.
- Skip analytics in debug sessions.
- Add the missing release notes.
- Keep the starfield steady after refresh and navigation.
- Unframe Steam header portraits and use Exo 2 subtitle.
- Match Steam library hero and logo upload sizes.
- Keep in-game login to email only.
- Split in-game sign-in and account screens.
- Stop invalid Publish builds runs on main pushes.
- Pad account forms, collect signup name, and finish password reset.
- Hide the create form after signup until email confirm.
- Resume Play after menu script edits and clear nullable warnings.
- Arrange Steam header cards in columns.
- Stack Steam header cards in offset columns.
- Space Steam header cards as vertical marquees.
- Parse live Postgres URLs with reserved password characters.
- Bind the live host container on all interfaces.
- Force HTTP/1.1 on the live game host vhost.
- Return confirm and reset mail links to the game.
- Remove unused account portrait race buttons.
- Pad inner panels and collapse match setup.
- Keep the signed-in session across game restarts.
- Host keeps the last pack when a newer rules version cannot load.
- Refresh card library before online search.
- Refresh menu rules footer after a failed catalog check.
- Shorten main menu game rules footer copy.
- Copy only the online invite code.
- Send admin login and sidebar to revisions.
- Clear login email and password after sign-in and sign-out.
- Run macOS sign job on macos-15.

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
