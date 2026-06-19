# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.0] - 2026-06-19

### Fixed

- Geodesic curves that cross the antimeridian (±180° longitude) now draw as a
  single continuous curve all the way to their destination, instead of stopping
  at the dateline. Previously only the first split segment was rendered, so
  routes such as trans-Pacific paths never reached their endpoint.

## [1.0.0] - 2022-04-25

### Added

- Ability to draw smooth geodesic curves.
- Ablity to customize and animate the curves.
- Published the package to npm (`npm i leaflet.smoothgeodesic`)

[unreleased]: https://github.com/hunter547/Leaflet.SmoothGeodesic/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/hunter547/Leaflet.SmoothGeodesic/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/hunter547/Leaflet.SmoothGeodesic/releases/tag/v1.0.0
