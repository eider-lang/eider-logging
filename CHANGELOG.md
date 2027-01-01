# Changelog

eider-logging's versions (semver). Before 1.0 the MAJOR.MINOR is the Eider toolchain's it goes
with (`eider` in eider.toml), the PATCH its own.

## 0.14.0

For Eider 0.14: the version and the `eider` series move to 0.14 with the toolchain, and the sources use `private` and `internal` in place of `pub`.
What you can use is the same as in 0.13.

## 0.13.0

For Eider 0.13: the version and the `eider` series move to 0.13 with the toolchain; no source changes.

## 0.12.0

For Eider 0.12: the version and the `eider` series move to 0.12 with the toolchain; no source changes.

## 0.11.1

- **New address: `https://github.com/eider-lang/eider-logging.git`** (it was under `klxdev`; eider-lang#314). A package is known by its address, so change
  every Eider library in your `eider.toml` together, each with `version = "0.11.1"` or later. A project that keeps the old addresses
  stays on 0.11.0, which still works. Nothing else changes.

## 0.11.0

For Eider 0.11: the version and the `eider` series move to 0.11 with the toolchain; no source changes.

## 0.10.0

For Eider 0.10: the version and the `eider` series move to 0.10 with the toolchain; no source changes.

## 0.9.0

For Eider 0.9: the version and the `eider` series move to 0.9 with the toolchain; no source changes.

## 0.8.0

For Eider 0.8: the version and the `eider` series move to 0.8 with the toolchain; no source changes.

## 0.7.1

For Eider 0.7.10. No library change; the 0.7.0 section of this file is corrected.

## 0.7.0

First release, for Eider 0.7 (`eider = "0.7"`): `std/log` of Eider 0.7.2 moved out of std (eider-lang #216).

- The API is std/log's under the package name: `import logging`, `logging.new`, `to_stdout`, `fields`, `format`, `rfc3339`, `Logger` with `with`, `at`, `enabled`, `log`, `debug`, `info`, `warn`, `error`.
- Added (eider-lang #213): the level `Off` (`logging.off()`; nothing is written at or below it) and a memory sink for tests (`logging.memory()`, `logging.to_memory`, `Memory.records`, `lines`, `len`, `clear`, `Record.field`).
- Added: `Logger.with_context(f)`, a function supplying fields for every record written, the hook for trace and span ids (eider-lang #215).
- Changed: `Logger` has a fourth field (`ctx`) and `Dest` a variant `Mem`; build a logger with `new`, `to_stdout` or `to_memory`.
