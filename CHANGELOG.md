# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 2.1.2 - RELEASEME

### Added

### Changed

### Deprecated

### Experimental

### Removed

### Fixed

- Non-printable (7-bit ASCII) characters are also rendered as reversed ^X in
  the terminal, like they are inside the pager. Unfortunately, the Nul
  character (^@), i.e. the most important non-printable one, cannot be rendered
  at all, and it also isn't displayed in less if it's contained in the head.

### Security

## 2.1.1 - 30-Nov-2026

### Removed

- smartless-recall doesn't require `globmatch` (and therefore the shell-basics
  dependency) any more.

### Fixed

- Passed FILE(s) with fewer or equal than `SMARTLESS_NUM_LINES` lines that
  still require paging because of long lines aren't captured in
  `SMARTLESS_CAPTURE_DIR`, just like larger files.

### Security

## 2.1.0 - 04-Aug-2026

### Changed

- smartless-recall directly parses grep arguments without requiring wrapping
  those in `--grep GREP-ARGS ... ;` - that's too cumbersome and hard to
  remember.
- smartless-recall also supports an appended SIMPLECOMMAND (in addition to
  `-c|--command|--exec`).

### Fixed

- smartless-recall ignores any directories in `SMARTLESS_CAPTURE_DIR` and
  handles a completely empty directory
- smartless-recall correctly parses a PATTERN argument (instead of
  COMMAND-ARGS) after `grep` arguments that don't supply a pattern (i.e.
  everything but `-e|--regexp|-f|--file`).

## 2.0.2 - 11-Feb-2025

### Fixed

- less eats the head's last char right at the end of the line
- Avoid "smartless: line 148: $1: substring expression < 0" in small terminal

## 2.0.1 - 05-Oct-2024

### Fixed

- Truncation algorithm did not consider the tab width, resulting in occasional
  printing of a truncation message even though the whole contents were printed
  without a pager.

## 2.0.0 - 04-Oct-2024

### Changed

- Truncation now happens in the middle, not at the end of the output.

## 1.5.0 - 14-Jan-2020

### Added

- Implementated capture and recall

## 1.0.0 - 28-Mar-2017

- Forked and made first changes

<!-- markdownlint-disable-file MD024 -->
