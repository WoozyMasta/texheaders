<!-- markdownlint-disable MD024 -->
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog][],
and this project adheres to [Semantic Versioning][].

<!--
## Unreleased

### Added
### Changed
### Removed
-->

## [0.1.2][] - 2026-12-07

### Deprecated

* Mark this module as deprecated.
  Its functionality moved to `github.com/woozymasta/paa/texheaders`.

### Changed

* go 1.22 and paa v0.7.0

[0.1.2]: https://github.com/WoozyMasta/texheaders/compare/v0.1.1...v0.1.2

## [0.1.1][] - 2026-02-18

### Added

* `BuildOptions.Workers` parallelism modes for builder:
  serial by default (`0`/`1`), explicit worker count (`>1`), and
  `WorkersAuto` (`-1`) auto-selection mode.
* `WorkersAuto` constant and worker-resolution helpers for predictable
  opt-in parallel builds.
* `BenchmarkBuildFromAppendedFilesWorkers` with `Workers=0/4/8/16` cases.
* Builder worker-parity and worker-resolution tests.
* New sentinel errors: `ErrEmptyInputPath` and `ErrNilFile`.

### Changed

* Updated `github.com/woozymasta/paa` to `v0.2.2`, which is faster overall
  (including encode/decode and metadata paths).
* Build pipeline now uses `paa` header-only metadata API
  (`DecodeMetadataHeaders`) instead of full tag-map metadata decode.
* Builder internals now avoid unnecessary re-sorting when appended inputs are
  already ordered.
* Decode/encode internals reduced append growth in fixed-size slices
  (`Textures` and `MipMaps`) by pre-sizing and index assignment.
* Read/write internals improved byte/string I/O paths
  (`io.ByteReader`/`io.StringWriter` fast paths).

[0.1.1]: https://github.com/WoozyMasta/texheaders/compare/v0.1.0...v0.1.1

## [0.1.0][] - 2026-02-08

### Added

* First public release

[0.1.0]: https://github.com/WoozyMasta/texheaders/tree/v0.1.0

<!--links-->
[Keep a Changelog]: https://keepachangelog.com/en/1.1.0/
[Semantic Versioning]: https://semver.org/spec/v2.0.0.html
