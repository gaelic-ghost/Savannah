# Savannah

*Your Safari Tour-Guide. Powered by SwiftASB and Codex*

## Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [Development](#development)
- [Repo Structure](#repo-structure)
- [Release Notes](#release-notes)
- [License](#license)

## Overview

### Status

Savannah is in early development, and is maintained by Gale.

### What This Project Is

Savannah is a native Apple app repo that combines a SwiftUI macOS host app, a Safari App Extension target, and a Safari Web Extension target. The near-term goal is to turn that scaffold into a Safari tour-guide surface that can inspect tabs, coordinate extension-backed browser actions, and eventually expose a Codex-friendly browser control path.

### Motivation

The project exists to explore a Safari-first automation surface that stays as close as possible to Apple-managed extension APIs before reaching for heavier native automation. It also serves as a proving ground for how Codex can talk to a local browser backend through repo-owned plugin and extension code.

## Quick Start

Savannah is still early. Open `Savannah.xcodeproj` in Xcode to inspect the app target, tests, Safari App Extension target, and Safari Web Extension target while the product surface is being shaped.

## Usage

The repository currently contains:

- A SwiftUI macOS app target named `Savannah`
- Unit and UI test targets for the host app
- A Safari App Extension target named `SafariTourGuide`
- A Safari Web Extension target named `SpiderWeb`
- Early Codex-plugin and browser-command experimentation tracked in the roadmap

## Development

Use Xcode for project, target, scheme, and file-membership changes. Use `scripts/repo-maintenance/validate-all.sh` for the current repo-maintenance validation baseline. The repo also now ships a local Codex environment at `.codex/environments/xcode-project.toml` for isolated worktree builds and tests with `DerivedData` kept inside the checkout.

## Repo Structure

```text
.
├── Savannah.xcodeproj/
├── Savannah/
├── SavannahTests/
├── SavannahUITests/
├── SafariTourGuide/
├── SpiderWeb/
├── scripts/repo-maintenance/
├── AGENTS.md
├── README.md
└── ROADMAP.md
```

## Release Notes

No tagged releases have shipped yet.

## License

TBD
