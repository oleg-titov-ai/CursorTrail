# Future Work

Small improvements to consider next.

## Short Term

- Extend the existing README usage-guide link with links to the product overview and release checklist.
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
- Add packaged release build.
- Add release notes for each version.

## Portfolio

- Show the app visually.
- Keep the local-first message clear.
