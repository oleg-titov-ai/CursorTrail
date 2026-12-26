# Future Work

Small improvements to consider next.

## Short Term

- Refresh the existing `docs/screenshots/preview-menu.png` against the current status-and-Quit menu; label any mockups of planned controls.
- Add a short visual demo of the fixed blue fading trail.
- Implement automatic display-topology refresh; the current version creates overlays only at launch, so the [usage guide](usage-guide.md) recommends relaunching after layout changes.
- Add a regression check that coalesces duplicate display notifications and ignores stale topology generations.
- Add a regression check that disable or quit wins over queued topology refreshes so overlays cannot reappear afterward.
- Add a regression check that unchanged displays keep their existing overlay instances during a coalesced topology refresh.
- Add a regression check for a rapid display-scale change followed by disconnect, ensuring no overlay remains bound to the removed screen.

## Medium Term

- Add launch at login.
- Add custom trail colors.
- Add packaged release build. The current [`build.sh`](../build.sh) produces an ad-hoc signed local bundle and hard-codes both bundle version fields to `1.0.0`; introduce an explicit release-version input before distributing versioned artifacts.
- Keep the intended release version, generated `Info.plist`, artifact filename, and [changelog](../CHANGELOG.md) consistent. Verify the resulting bundle using the [release checklist](release-checklist.md); do not label a local build as a distributed or notarized release.

## Portfolio

- Show the app visually.
- Keep the local-first message clear.
