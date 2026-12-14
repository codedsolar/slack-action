# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.5.1] - 2026-12-14

### Changed

- Bump dependencies
- Remove obsolete pnpm overrides

### Fixed

- Fix audit issues

## [1.5.0] - 2026-11-12

### Added

- Add support for `fields-mode` input
- Add support for `ignore-merge-lock` input
- Add support for `preserve-color` input

### Changed

- Bump dependencies

### Fixed

- Fix audit issues
- Fix field and keyword parsing edge cases
- Fix silent success when Slack notify fails

## [1.4.1] - 2026-10-10

### Changed

- Bump dependencies

### Fixed

- Fix audit issues

## [1.4.0] - 2026-07-20

### Added

- Add `@slack/types` and `@slack/web-api` as direct dependencies

### Changed

- Bump `tsconfig.json` target from `es6` to `es2022`
- Bump dependencies
- Improve maintainability
- Migrate `@actions/core` from `2.0.3` to `3.0.1`
- Migrate `@actions/github` from `8.0.1` to `9.1.1`
- Migrate `@slack/bolt` from `4.7.3` to `5.0.0`
- Migrate from CJS to ESM
- Migrate from [Yarn] to [pnpm]
- Migrate from `@vercel/ncc` to `esbuild`
- Remove obsolete and redundant dependencies

### Fixed

- Fix issue with hardcoded "test" in `getInt()` error message

## [1.3.0] - 2026-07-08

### Added

- Add more tests

### Changed

- Bump dependencies
- Improve maintainability
- Increase test coverage from `49%` to `67%`
- Migrate `@actions/core` from `1.10.1` to `2.0.3`
- Migrate `@actions/github` from `6.0.0` to `8.0.1`
- Migrate `@slack/bolt` from `3.17.1` to `4.7.3`
- Refactor some existing code

### Fixed

- Fix audit issues

## [1.2.0] - 2024-03-11

### Added

- Add support for non-Linux platforms

### Changed

- Bump `@actions/core` from `1.10.0` to `1.10.1`
- Bump `@actions/github` from `5.1.1` to `6.0.0`
- Bump `@slack/bolt` from `3.12.2` to `3.17.1`
- Bump `sprintf-js` from `1.1.2` to `1.1.3`
- Bump dependencies
- Move away from [Docker] container to using `node20`
- Refactor some existing code

## [1.1.0] - 2023-02-17

### Added

- Add more tests
- Add support for `port` input
- Add support for `port-retries` input
- Add support for an automatic bumping of unavailable ports

### Changed

- Increase test coverage from `13%` to `49%`
- Refactor some existing code

## 1.0.0 - 2023-01-27

First release.

[unreleased]: https://github.com/codedsolar/slack-action/compare/v1.5.1...HEAD
[1.5.1]: https://github.com/codedsolar/slack-action/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/codedsolar/slack-action/compare/v1.4.1...v1.5.0
[1.4.1]: https://github.com/codedsolar/slack-action/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/codedsolar/slack-action/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/codedsolar/slack-action/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/codedsolar/slack-action/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/codedsolar/slack-action/compare/v1.0.0...v1.1.0
[docker]: https://www.docker.com/
[pnpm]: https://pnpm.io/
[yarn]: https://yarnpkg.com/
