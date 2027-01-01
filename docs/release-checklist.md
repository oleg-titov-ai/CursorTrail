# Release Checklist

Use this checklist before publishing a CursorTrail release or portfolio update.

## Build

- [ ] `build.sh` runs successfully on macOS.
- [ ] `CursorTrail.app` is created.
- [ ] The application binary exists at `CursorTrail.app/Contents/MacOS/CursorTrail`.
- [ ] `Info.plist` is valid (`plutil -lint CursorTrail.app/Contents/Info.plist`).
- [ ] Verify the final local bundle with `codesign --verify --deep --strict CursorTrail.app` from the repository root.
- [ ] Check the [GitHub Actions build workflow](../.github/workflows/build.yml): it builds on `macos-latest` for pushes to `main` with changes outside the ignored paths and pull requests targeting `main`, while pushes changing only Markdown or `docs/` paths are filtered out. For documentation-only updates, record that no new push build is expected rather than treating an earlier build as a fresh result. For a release, verify a build of the intended source revision and complete the local checks above. CI checks the executable, bundle metadata and ad-hoc signature through the build script; it does not launch the app or test pointer behavior. The workflow also has no artifact-upload or release-publishing step, so a successful build does not provide a downloadable release bundle.

## App Behavior

- [ ] The menu-bar icon appears after launch and offers Quit.
- [ ] The fixed blue trail fades smoothly as the pointer moves.
- [ ] Overlays do not intercept clicks on underlying windows.
- [ ] Quit closes the app cleanly and removes all trail overlays.

### Future feature checks

Leave these untested until the controls are implemented (see the [README](../README.md)):

- [ ] Enable and disable actions work.
- [ ] Trail length, style, and opacity options work.
- [ ] Settings persist after app restart.

## macOS Compatibility

- [ ] Record the actual macOS version and architecture for each manual launch test separately from the CI runner; a green build or minimum-version bundle metadata is not evidence of runtime compatibility.
- [ ] Fullscreen behavior is documented.
- [ ] Multi-display behavior is checked.
- [ ] Accessibility or privacy prompts are understood.

## Documentation

- [ ] README is current.
- [ ] Screenshots match the current interface.
- [ ] Product overview is current.
- [ ] Changelog includes release notes.
- [ ] Known limitations are documented.

## Security and Privacy

- [ ] The app does not use analytics.
- [ ] The app does not call external APIs.
- [ ] No secrets or credentials are included.
- [ ] Confirm pointer coordinates and timestamps are used only for the transient in-memory trail, never written to disk or transmitted. The current [source](../CursorTrail.swift) samples the pointer continuously and prunes points older than 0.5 seconds on each timer tick; do not describe that as a persistent activity log. Any future persisted preferences must remain on the device.

## Release Packaging

- [ ] Version number is selected and matches both `CFBundleVersion` and `CFBundleShortVersionString` in the generated `Info.plist` (both are currently fixed at `1.0.0` in `build.sh`).
- [ ] Inspect binary architecture with `file CursorTrail.app/Contents/MacOS/CursorTrail` from the repository root before labelling a release. The build script has no explicit multi-architecture target or universal-binary packaging step.
- [ ] Release notes are prepared.
- [ ] Signed or ad-hoc signing status is clear.
- [ ] DMG packaging status is clear.
- [ ] Public download instructions are accurate.
