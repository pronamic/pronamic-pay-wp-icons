# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.0] - 2026-12-01

### Changed

- The minimum PHP version is now 8.3.
- Excluded `scripts/`, `.wordpress-org/` and `phpstan.neon.dist` from git archive exports, so they are no longer included in Composer installs.

## [1.0.0] - 2026-11-04

### Added

- Pronamic Pay icon collection with 18 payment method icons for the WordPress 7.1 Icon API.
- Payment method icons block pattern.

### Composer

- Added `automattic/jetpack-autoloader` `v6.0.3`: hardened path handling (security fix). [Changelog](https://github.com/Automattic/jetpack-autoloader/blob/v6.0.3/CHANGELOG.md)
- Added `composer/installers` `v2.3.0`: new installers for Botble, ConcreteCMS and Fork CMS 6, and new Drupal and Moodle types. [Release](https://github.com/composer/installers/releases/tag/v2.3.0)

[unreleased]: https://github.com/pronamic/pronamic-pay-wp-icons/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/pronamic/pronamic-pay-wp-icons/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/pronamic/pronamic-pay-wp-icons/releases/tag/v1.0.0
