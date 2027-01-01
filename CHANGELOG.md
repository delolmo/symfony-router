# Changelog

All notable changes to this project are documented in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [4.4.0] - 2027-01-01

### Security

- Exclude `symfony/routing` and `symfony/psr-http-message-bridge` 8.2.0 and 8.2.1: the 8.1.15 floor did not cover the 8.2 branch, whose fix for CVE-2026-149619, CVE-2026-149620, CVE-2026-149621, CVE-2026-149647 and CVE-2026-149648 is 8.2.2.
- Conflict with `symfony/http-foundation` below 8.1.15 and with 8.2.0 and 8.2.1, the releases without the 16 December 2026 fixes (CVE-2026-149601, CVE-2026-149602, CVE-2026-149603, CVE-2026-149622, CVE-2026-149628, CVE-2026-150267, CVE-2026-151222, CVE-2026-151726); the bridge alone allows any 7.4 or 8.x release.

## [4.3.0] - 2026-12-27

### Security

- Require PHP 8.4.29 or later on 8.4, 8.5.14 or later on 8.5 and 8.6.1 or later on 8.6, the 17 December 2026 security releases (CVE-2024-8928, CVE-2026-128988, CVE-2026-150185, CVE-2026-150387, CVE-2026-150630, CVE-2026-150690, CVE-2026-150691, CVE-2026-150728, CVE-2026-150739, CVE-2026-151055, CVE-2026-151056, CVE-2026-151070, CVE-2026-151083, CVE-2026-151112, CVE-2026-151113).
- Require `symfony/routing` 8.1.15 or later, the release fixing CVE-2026-149619, CVE-2026-149620 and CVE-2026-149621.
- Require `symfony/psr-http-message-bridge` 8.1.15 or later, the release fixing CVE-2026-149647 and CVE-2026-149648.

## [4.2.0] - 2026-12-10

### Security

- Require PHP 8.4.28 or later on 8.4 and 8.5.13 or later on 8.5, the 19 November 2026 security releases (CVE-2026-115560, CVE-2026-126714, CVE-2026-127960, CVE-2026-128064, CVE-2026-128090, CVE-2026-129289, CVE-2026-129291, CVE-2026-129292, CVE-2026-129481, CVE-2026-129496, CVE-2026-129501, CVE-2026-129506, CVE-2026-129538, CVE-2026-15353, and on 8.5 also CVE-2026-129182, CVE-2026-129474, CVE-2026-48841, CVE-2026-129438). PHP 8.6 is tested in CI.
- Require `symfony/routing` 8.1.12 or later, the release fixing CVE-2026-133746 and CVE-2026-133754.

## [4.1.2] - 2026-10-29

### Changed

- The package description and keywords say more precisely what the middleware does, so it is easier to find on Packagist.

## [4.1.1] - 2026-10-27

### Changed

- Same code as 4.1.0, republished from a history without the `.claude/` directory. 4.1.0 is withdrawn: its tag was moved after Packagist published it, and Packagist keeps published versions immutable.
- `.claude/` is ignored.

## [4.1.0] - 2026-10-27 [YANKED]

### Security

- Require PHP 8.4.27 or later on 8.4 and 8.5.12 or later on 8.5, the releases fixing CVE-2026-109618 and CVE-2026-109619.
- Require `symfony/routing` 8.0.13 or later; earlier 8.0 releases have published security advisories.
- Error responses carry the standard reason phrase instead of the routing exception's message, which could echo the requested path or reveal the routing configuration.

### Changed

- The constructor accepts any `RequestMatcherInterface&RequestContextAwareInterface`, such as a `UrlMatcher`, not only a `Router`. Passing a `Router` works as before.
- `symfony/config` is no longer required. Applications that load routes through `Router` and a file loader must require it themselves.
- `psr/http-factory` and `psr/http-server-handler`, whose interfaces the middleware uses, are required directly; `psr/http-message` 1.1 is the lowest version allowed.

## [4.0] - 2025-12-08

- Last release before this changelog.

[Unreleased]: https://github.com/delolmo/symfony-router/compare/4.4.0...HEAD
[4.4.0]: https://github.com/delolmo/symfony-router/compare/4.3.0...4.4.0
[4.3.0]: https://github.com/delolmo/symfony-router/compare/4.2.0...4.3.0
[4.2.0]: https://github.com/delolmo/symfony-router/compare/4.1.2...4.2.0
[4.1.2]: https://github.com/delolmo/symfony-router/compare/4.1.1...4.1.2
[4.1.1]: https://github.com/delolmo/symfony-router/compare/4.0...4.1.1
[4.0]: https://github.com/delolmo/symfony-router/releases/tag/4.0
