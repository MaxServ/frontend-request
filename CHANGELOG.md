# Change Log

This changelog is according to [Keep a Changelog](http://keepachangelog.com).

All notable changes to this project will be documented in this file.
We will follow [Semantic Versioning](http://semver.org/).

## [2.0.3] - 2026-12-21

### Fixed

- Failing CI for TYPO3 12 installs and newer Guzzle

## [2.0.2] - 2026-12-21

### Fixed

- Repeated requests for the same page no longer return the first, cached response

## [2.0.1] - 2026-04-30

### Fixed

- Migrated documentation to the new PHP-based rendering
- Github workflow adjusted for TYPO3 14 testing
- Changed event dispatching to work with normal return types

## [2.0.0] = 2026-02-19

### Added

- TYPO3 14 Support
- Functional and unit tests

### Removed

- PHP 8.1 support

## 1.0.0 - 2025-11-07

### Added

- First version of the extension, javascript to make a frontend request and returning a json with page information
