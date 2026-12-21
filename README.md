# VibeCode Doctor by LEHA

[![Release](https://img.shields.io/github/v/release/leha-os/vibecode-doctor)](https://github.com/leha-os/vibecode-doctor/releases)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

Offline code quality scanner for vibe-coded projects. Drop a project folder
or a `.zip` archive into the browser and get a structured health report:
duplicated code, unreferenced files, broken imports, dependency cycles,
exposed credentials, and technical risk patterns common in AI-generated code.

Everything runs locally in the browser. Source code is never uploaded,
never sent to a server, and never leaves the device.

**Use it online:** https://leha.world/vibecode-doctor/

**Download:** [latest release](https://github.com/leha-os/vibecode-doctor/releases/latest)
- unzip and open `index.html`. Current version: **v1.0.1** (see
[CHANGELOG](CHANGELOG.md)).

![VibeCode Doctor](docs/screenshot.png)

## Features

- **Duplication analysis** - repeated code blocks with file and line ranges,
  identical files, duplicate functions, API routes, SQL queries, CSS selectors
  and repeated string literals.
- **Reference integrity** - broken imports and asset references, dependency
  cycles, and files with no recorded references (flagged as *verify first*,
  never auto-deleted).
- **Security and risk patterns** - possible exposed credentials, `eval()`,
  direct `innerHTML` assignment, empty catch blocks, leftover debug code,
  hard-coded local addresses and unfinished placeholder content.
- **Dependency review** - packages with no recorded usage and undeclared
  dependencies, based on `package.json`.
- **Project overview** - detected stack, source distribution by language,
  test file detection and configuration presence.
- **AI remediation prompts** - one click copies a strict, scoped fix prompt
  (high-severity only, or the full report) that forces an AI coding assistant
  to work in small groups, verify with real build/test commands, and report
  honestly.
- **Markdown export** - download the full analysis as a `.md` report.
- **Nested ZIP support** - archives inside archives are extracted recursively.
- **Template Guard** - approve a file as the reference template, then verify
  other files against it and copy a correction prompt for any drift.
- **Composite health score** - a 0-100 score tracked across scans so
  optimization progress is measurable.

## Usage

Open `index.html` in a modern browser (Chrome or Edge recommended for
in-browser ZIP decompression), then either:

1. Drag and drop a project folder or `.zip` file, or
2. Use **Choose ZIP file** / **Choose folder**.

Adjust the duplication threshold (minimum repeated block size, in lines) and
optionally include `.json` files in the scan. Use **View sample** to explore
the report format with built-in demo data.

No installation, no build step, no dependencies. A single self-contained
HTML file.

## Privacy

Analysis is performed entirely client-side using the File API and the
`DecompressionStream` API. No network requests are made with your code.

## Limitations

- Static, heuristic analysis: findings marked *verify first* require human
  confirmation before removal.
- Dynamic imports, runtime-generated references and framework conventions
  may not be fully resolved.
- ZIP entries using unsupported compression methods or passwords cannot be
  extracted in the browser.

## License

Copyright (c) 2026 LEHA

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) and
[NOTICE](NOTICE) for details.
