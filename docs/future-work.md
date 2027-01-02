# Future Work

Small improvements to consider next.

## Short Term

- Refresh the existing `docs/screenshots/preview-menu.png` against the current status-and-Quit menu; label any mockups of planned controls.
- Add a short visual demo of the fixed blue fading trail.
- Implement automatic display-topology refresh; the current version creates overlays only at launch, so the [usage guide](usage-guide.md) recommends relaunching after layout changes.
- Once automatic topology refresh is implemented, add regression coverage for duplicate notifications and stale generations, preserving overlays for unchanged displays, disable or Quit during a queued refresh, and a scale change followed by disconnect (no overlay should survive on the removed screen). These are acceptance scenarios for the future feature, not tests of the current launch-only layout.

## Medium Term

- Add launch at login.
- Add custom trail colors.
- Add a packaged release build driven by one explicit version input. The current [`build.sh`](../build.sh) produces an ad-hoc signed local bundle and hard-codes both version fields to `1.0.0`. For the future packaging path, verify that the intended version agrees with both `Info.plist` fields, the artifact filename and the [changelog](../CHANGELOG.md); follow the [release checklist](release-checklist.md) and do not label a local build as a distributed or notarized release.

## Portfolio

- Show the app visually.
- Keep the local-first message clear.
