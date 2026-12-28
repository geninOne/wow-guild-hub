# Changelog

All notable changes to WoW Guild Hub. Version numbers follow
[Semantic Versioning](https://semver.org/): patch for fixes, minor for new content,
major for changes that require operators to adjust something.

This file is maintained by [release-please](https://github.com/googleapis/release-please) from the
[Conventional Commits](https://www.conventionalcommits.org/) on `main`. Please do not edit it by hand; see
[CONTRIBUTING.md](CONTRIBUTING.md#commits-and-versions).

## [3.1.3](https://github.com/geninOne/wow-guild-hub/compare/v3.1.2...v3.1.3) (2026-12-28)


### Bug Fixes

* **deps:** Bump @netlify/functions from 6.1.2 to 7.0.0 ([#42](https://github.com/geninOne/wow-guild-hub/issues/42)) ([e43f070](https://github.com/geninOne/wow-guild-hub/commit/e43f070d63a217af4f9a0b230afc0aec1f7eb2ba))

## [3.1.2](https://github.com/geninOne/wow-guild-hub/compare/v3.1.1...v3.1.2) (2026-12-11)


### Bug Fixes

* **dungeons:** show raids as open instead of locked ([#38](https://github.com/geninOne/wow-guild-hub/issues/38)) ([7e3a8d5](https://github.com/geninOne/wow-guild-hub/commit/7e3a8d57ba813c3c0ac0692392ef06ed1f2b3bd6))

## [3.1.1](https://github.com/geninOne/wow-guild-hub/compare/v3.1.0...v3.1.1) (2026-12-11)


### Bug Fixes

* **deps:** Bump the minor-and-patch group with 4 updates ([#37](https://github.com/geninOne/wow-guild-hub/issues/37)) ([d9a274f](https://github.com/geninOne/wow-guild-hub/commit/d9a274f6882bfb9cd8a6b331d4b2460c7bd69d72))
* **deps:** Bump the minor-and-patch group with 8 updates ([#35](https://github.com/geninOne/wow-guild-hub/issues/35)) ([d682b61](https://github.com/geninOne/wow-guild-hub/commit/d682b6197a8ced008147b329ae30708d98c3f8ea))

## [3.1.0](https://github.com/geninOne/wow-guild-hub/compare/v3.0.0...v3.1.0) (2026-11-27)


### Features

* **ci:** fork-specific exceptions for check:english ([#33](https://github.com/geninOne/wow-guild-hub/issues/33)) ([0af7282](https://github.com/geninOne/wow-guild-hub/commit/0af7282eb4454c0591d3a7b223a688d58bef7fdb))

## [3.0.0](https://github.com/geninOne/wow-guild-hub/compare/v2.1.5...v3.0.0) (2026-11-27)


### ⚠ BREAKING CHANGES

* English extension API with 2.x compatibility ([#29](https://github.com/geninOne/wow-guild-hub/issues/29))

### Bug Fixes

* **deps:** Bump the minor-and-patch group with 2 updates ([#20](https://github.com/geninOne/wow-guild-hub/issues/20)) ([fa7e7fb](https://github.com/geninOne/wow-guild-hub/commit/fa7e7fb99428acc33d864538929ddc578b9613c4))


### Code Refactoring

* English extension API with 2.x compatibility ([#29](https://github.com/geninOne/wow-guild-hub/issues/29)) ([8005ed4](https://github.com/geninOne/wow-guild-hub/commit/8005ed4e06b1da36f97693caad9d073646973164))

## [2.1.5](https://github.com/geninOne/wow-guild-hub/compare/v2.1.4...v2.1.5) (2026-11-27)


### Bug Fixes

* account-wide achievements count for the main character only ([#14](https://github.com/geninOne/wow-guild-hub/issues/14)) ([76f6ac3](https://github.com/geninOne/wow-guild-hub/commit/76f6ac334a5d90d9fc599ca21e75ac7adc3057f7))

## [2.1.4](https://github.com/geninOne/wow-guild-hub/compare/v2.1.3...v2.1.4) (2026-11-27)


### Bug Fixes

* per-character dungeon progress instead of account-wide achievements ([#13](https://github.com/geninOne/wow-guild-hub/issues/13)) ([cfab77d](https://github.com/geninOne/wow-guild-hub/commit/cfab77d13b034a9632cc7da15f8f0a0b1cd94dea))

## [2.1.3](https://github.com/geninOne/wow-guild-hub/compare/v2.1.2...v2.1.3) (2026-11-27)


### Bug Fixes

* guild collector stops fetching new characters before the end of its budget ([#11](https://github.com/geninOne/wow-guild-hub/issues/11)) ([4ecbc06](https://github.com/geninOne/wow-guild-hub/commit/4ecbc061a6fc6fad1835ee1b24f86738bcd06b50))
* static collector makes progress again ([#10](https://github.com/geninOne/wow-guild-hub/issues/10)) ([06d255e](https://github.com/geninOne/wow-guild-hub/commit/06d255edb3199e58fdc6cb160d195f132550de6c))

## [2.1.2](https://github.com/geninOne/wow-guild-hub/compare/v2.1.1...v2.1.2) (2026-11-26)


### Bug Fixes

* dedicated budget for character stats, static collector every 4 hours ([#8](https://github.com/geninOne/wow-guild-hub/issues/8)) ([4b1d3e4](https://github.com/geninOne/wow-guild-hub/commit/4b1d3e4a1e131230adb843679af99fd721fe7a12))

## [2.1.1](https://github.com/geninOne/wow-guild-hub/compare/v2.1.0...v2.1.1) (2026-11-26)


### Bug Fixes

* retry missing icons and fill item levels from the item endpoint ([#6](https://github.com/geninOne/wow-guild-hub/issues/6)) ([f7a8f3e](https://github.com/geninOne/wow-guild-hub/commit/f7a8f3e9eb538b78bf7ed5612c236f9c7d03dca2))

## [2.1.0](https://github.com/geninOne/wow-guild-hub/compare/v2.0.0...v2.1.0) (2026-11-26)


### Features

* stats tab on the character page ([#4](https://github.com/geninOne/wow-guild-hub/issues/4)) ([f92853d](https://github.com/geninOne/wow-guild-hub/commit/f92853dbc0323b68ae0becf13cad9824e2b91df2))

## 2.0.0 (2026-11-26)

First public version. The site was built for a community of two guilds in WoW Forever and can now
be used by any guild.

- **Guild, characters, professions:** member list with filters, character pages with gear, stats, talents,
  professions, reputation, dungeons and raids plus a monthly review, profession directory with recipes. Several guilds can be
  combined into one community.
- **Statistics:** class and level distribution, activity heatmap, guild statistics by week, month and
  all time, dungeons and raids of the whole guild.
- **Fun titles and weekly newspaper:** twelve titles per week with a hall of fame, and a weekly newspaper built from
  text blocks or, with your own AI gateway, written by Claude.
- **Languages:** German and English, optionally also Swabian and Bavarian (`WEBSITE_LANGUAGES`).
- **Configuration via environment variables only:** guild, rank names, game version, name, logo, colors, Discord,
  imprint and Umami (see `.env.example`). Imprint and privacy policy are templates with placeholders.
- **Extensions:** modules for custom tabs, pages, character data, newspaper articles and legal texts
  (`docs/extensions.md`).
- **Installation:** "Deploy to Netlify" button, data from the Blizzard API stored in Netlify Blobs, locally with
  Docker. Checks with oxlint, vitest, typecheck and build on every pull request, Dependabot for npm and Actions.
