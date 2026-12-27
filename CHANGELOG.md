# Changelog

All notable changes to VibeCode Doctor are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.2] - 2026-12-27

Cleaned export update.

## [1.0.1] - 2026-12-21

### Added

- Template Guard: approve a file as the reference template, verify other
  files against it, and copy a correction prompt for any drift.

## [1.0.0] - 2026-12-21

### Added

- First public release.
- Offline, in-browser analysis of a project folder or `.zip` archive:
  duplicated code, identical files, duplicate functions, API routes, SQL
  queries, CSS selectors and repeated string literals.
- Reference integrity checks: broken imports and asset references, dependency
  cycles, and unreferenced files flagged as *verify first*.
- Security and technical-risk patterns: possible exposed credentials,
  `eval()`, dynamic `innerHTML`, empty catch blocks, leftover debug code,
  hard-coded local addresses and unfinished placeholder content.
- Dependency review against `package.json`, project overview with detected
  stack, and a composite 0-100 health score tracked across scans.
- One-click AI remediation prompts and Markdown report export.
- Nested ZIP extraction, performed entirely on the device.
- Online version at https://leha.world/vibecode-doctor/
