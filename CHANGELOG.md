# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]


## [1.0.6] - 2026-11-29

- Updated python depenencies
- Updated .gitignore to ignore *.p2p files

## [1.0.5] - 2026-03-30

### Added

- Added python script to generate coverage badge

### Updated

- Updated CI workflow to remove the fragile svg generation in the workflow and point to new script.

## [1.0.4] - 2026-03-30

### Updated

- merged with main

## [1.0.3] - 2026-03-30

### Added

- SVG coverage badge construction.

### Updated

- Ci workflow to generate the svg coverage badge
- Readme coverag badge to use svg generated in CI

## [1.0.2] - 2026-03-30

### Added

- Added Badges
  
### Changed

- Updated Readme to make it easier to use
- release.py added library call
- ci -> added logic to build coverage badge in github
  

## [1.0.1] - 2026-03-30

### Added

- Added local release script
- Updated readme
- Created the first changelog
- Added dependency 'build' to dev to allow for release build.

## [1.0.0] - 2026-03-30

### Added

- Initial project scaffold for `netset2p2p`
- Library API and CLI entry point
- Basic conversion placeholder implementation
- Testing, linting, and typing setup
- GitHub Actions CI workflow
