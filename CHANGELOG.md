# Changelog

All notable changes to **Sculpting Framework** are documented in this file. This project adheres to [Semantic Versioning](https://semver.org/).

## [1.1.2](https://github.com/mskasal/sculpting-framework/compare/v1.1.1...v1.1.2) (2026-12-28)


### Bug Fixes

* restore the two lines that made the Claude directory refuse the update, so 1.1 can go live there ([#17](https://github.com/mskasal/sculpting-framework/issues/17)) ([ded701c](https://github.com/mskasal/sculpting-framework/commit/ded701c5929cb4908726d92cc063ac5e0f56e672))

## [1.1.1](https://github.com/mskasal/sculpting-framework/compare/v1.1.0...v1.1.1) (2026-12-28)


### Bug Fixes

* explain how to update in Antigravity, Codex and the skills CLI ([f5c1f9e](https://github.com/mskasal/sculpting-framework/commit/f5c1f9e049b289ccf40dd5f20fa427960751ccc3))
* install from the release branch, so an unreleased or old version is never installed ([#15](https://github.com/mskasal/sculpting-framework/issues/15)) ([f5c1f9e](https://github.com/mskasal/sculpting-framework/commit/f5c1f9e049b289ccf40dd5f20fa427960751ccc3))
* reword one sentence so the context file name does not read as a web address ([f5c1f9e](https://github.com/mskasal/sculpting-framework/commit/f5c1f9e049b289ccf40dd5f20fa427960751ccc3))

## [1.1.0](https://github.com/mskasal/sculpting-framework/compare/v1.0.6...v1.1.0) (2026-12-28)


### Features

* add an Unknowns List that keeps every open question and assumption in one place, where an outside service counts as known only after a real call ([#13](https://github.com/mskasal/sculpting-framework/issues/13)) ([e50acb8](https://github.com/mskasal/sculpting-framework/commit/e50acb89849e6513ae4a12339e62be24011baeaa))
* add Trial (POC) and Renewal (Revamp) work types, so a trial starts from one question and a revamp from what must stay the same ([e50acb8](https://github.com/mskasal/sculpting-framework/commit/e50acb89849e6513ae4a12339e62be24011baeaa))
* ask which users, existing flows and features a change affects before choosing a solution ([e50acb8](https://github.com/mskasal/sculpting-framework/commit/e50acb89849e6513ae4a12339e62be24011baeaa))
* check provider terms and consumer and contact law in an Outside Rules Gate, and give a recommended answer with every question ([e50acb8](https://github.com/mskasal/sculpting-framework/commit/e50acb89849e6513ae4a12339e62be24011baeaa))
* skip sign-off logs, capacity confirmations and the meeting fallback when one person decides and builds ([e50acb8](https://github.com/mskasal/sculpting-framework/commit/e50acb89849e6513ae4a12339e62be24011baeaa))


### Bug Fixes

* keep the old version in a revamp until rollback is no longer needed ([e50acb8](https://github.com/mskasal/sculpting-framework/commit/e50acb89849e6513ae4a12339e62be24011baeaa))
* no longer require a post-launch impact check to call work done, and ask for a short closing note instead ([e50acb8](https://github.com/mskasal/sculpting-framework/commit/e50acb89849e6513ae4a12339e62be24011baeaa))
* remove rules that were repeated or contradicted each other, and keep the five skills within the size of v1.0 ([e50acb8](https://github.com/mskasal/sculpting-framework/commit/e50acb89849e6513ae4a12339e62be24011baeaa))
* stop unanswered decisions from passing the gates, and present every outgoing message as a draft ([e50acb8](https://github.com/mskasal/sculpting-framework/commit/e50acb89849e6513ae4a12339e62be24011baeaa))

## [1.0.6](https://github.com/mskasal/sculpting-framework/compare/v1.0.5...v1.0.6) (2026-12-10)


### Bug Fixes

* remove web addresses and file names from plugin text for directory policy ([#11](https://github.com/mskasal/sculpting-framework/issues/11)) ([62e9bcc](https://github.com/mskasal/sculpting-framework/commit/62e9bccf7aaab823c9fe60ce8f7de3bc2b6e0372))

## [1.0.5](https://github.com/mskasal/sculpting-framework/compare/v1.0.4...v1.0.5) (2026-12-10)


### Bug Fixes

* add an optimized listing icon and track a release branch for the directory ([#9](https://github.com/mskasal/sculpting-framework/issues/9)) ([322f90d](https://github.com/mskasal/sculpting-framework/commit/322f90d94b2dbdec6c4f75f8392dc0c1ec0991fc))

## [1.0.4](https://github.com/mskasal/sculpting-framework/compare/v1.0.3...v1.0.4) (2026-12-10)


### Bug Fixes

* move the plugin into plugins/sculpting-framework so the directory scans only plugin files ([#7](https://github.com/mskasal/sculpting-framework/issues/7)) ([03bc11c](https://github.com/mskasal/sculpting-framework/commit/03bc11cb97ac375536b8bec606c01875dcab3d1f))

## [1.0.3](https://github.com/mskasal/sculpting-framework/compare/v1.0.2...v1.0.3) (2026-12-10)


### Bug Fixes

* remove bundled icon image so the plugin passes directory review ([#5](https://github.com/mskasal/sculpting-framework/issues/5)) ([b05e17f](https://github.com/mskasal/sculpting-framework/commit/b05e17f7565602aee5dc52e9bc76354b14fd8703))

## [1.0.2](https://github.com/mskasal/sculpting-framework/compare/v1.0.1...v1.0.2) (2026-12-10)


### Bug Fixes

* move plugin icon to .claude-plugin/icon.png for directory review ([#3](https://github.com/mskasal/sculpting-framework/issues/3)) ([dd73313](https://github.com/mskasal/sculpting-framework/commit/dd73313a30e9d9182c93c54d8ca6f64b7d3b2970))

## [1.0.1] - 2026-11-22

Refinements discovered during the first live end-to-end build using the installed `SKILL.md` plugin.

### Changed
- **`sculpting` & `sculpting-block`:** Clarified `manual`-mode SSoT storage (`docs/sculpt-<slug>.md` or in-thread) and git hygiene policy for `sculpting.context.md` in public/open-source repos.
- **`sculpting-rough-cut`:** Marked the Pre-Detail Spike (Template 5) gate explicitly as conditional *(if external/3rd-party or major technical unknowns exist; N/A for pure static/UI work)*.
- **`sculpting-detail`:** Added a solo-owner fast handoff rule — when there is a single technical owner (no parallel conflicts) and the sole decision maker already approved implementation in Rough Cut, post slices as an FYI and proceed straight to `sculpting-polish` without an extra blocking round.
- **`sculpting-polish`:** Marked live telemetry in the Done Gate as conditional *(if applicable — never violate privacy or no-tracker Red Lines)*.

## [1.0.0] - 2026-11-22

### Added
- Initial marketplace-ready release (`plugin.json`, `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`).
- 5 portable `SKILL.md` skills: `sculpting`, `sculpting-block`, `sculpting-rough-cut`, `sculpting-detail`, `sculpting-polish`.
- Core framework specification (`docs/framework-v1.0.md`) and 7-simulation empirical validation log (`docs/simulations.md`).
- Brand icon and international English `README.md`.
