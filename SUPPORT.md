# Support

CursorTrail is maintained as a small public portfolio project.

## Getting Help

Before opening an issue:

1. read the [README](README.md);
2. check the [usage guide](docs/usage-guide.md);
3. build the app locally;
4. test the app in normal desktop windows;
5. check whether the issue only happens in fullscreen apps.

## What to Include in an Issue

- short problem description;
- steps to reproduce;
- macOS version and CPU architecture (Apple silicon or Intel);
- for build issues, the Swift version from `swiftc --version` and the relevant sanitized error line; for launch issues, the architecture of the local bundle executable from `file CursorTrail.app/Contents/MacOS/CursorTrail` (run from the repository root);
- source commit or release version;
- whether the issue occurs with one or multiple displays;
- whether the display layout changed after launch;
- whether quitting and relaunching with the final layout resolves it.

Use the repository's [Bug report template](.github/ISSUE_TEMPLATE/bug_report.yml) when reporting a reproducible issue. If reproducing on a release or older revision, identify it and rebuild the latest `main` when possible. The bug report form requires confirmation that `main` was tested: if you cannot perform that check, keep the reproduction details locally for now rather than marking it complete based on a different build.

The current version uses a fixed blue fading trail and has no selectable style, length, or opacity settings. Report those settings only when testing a future revision that actually provides them. For the current revision, describe pointer motion, fading, click-through and Quit behavior instead of selecting a trail option.

## What Not to Include

Do not include private screenshots, Apple Developer credentials, signing certificates, personal system logs, or unrelated files.

## Known Limitation

Some fullscreen apps and protected macOS surfaces may draw above the CursorTrail overlay.

## Project Status

This is not a commercial support channel. Issues and improvements are handled as time allows.
