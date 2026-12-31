# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.0.2] - Unreleased

### Added

- **`aipay` has a manual page, `man aipay`.** It is written by hand in
  `rust/man/aipay.1`, because the program reads its own arguments, and a
  test compares it with `aipay --help` both ways.
- `aipay --help` and `aipay --version`. Before, both started the server.
- `rust/Makefile` with `make man`, `make install`, `make uninstall` (with
  `PREFIX` and `DESTDIR`) and `make man-check`, and a CI workflow that
  runs the tests and the last of these.

### Changed

- **The Rust crate's MSRV is now Rust 1.89.0** (was 1.67.1), the floor
  shared by the maintainer's Rust repositories. The old floor was never
  buildable: `reqwest` 0.12 and the `[lints]` table both need far newer
  toolchains.

### Fixed

- `rust/` builds again on current toolchains: `PaymentResult` derives
  `Debug` and `process_payment` is `pub(crate)`, as the manifest's own
  `forbid` lints require.
