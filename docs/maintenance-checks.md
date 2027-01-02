# Maintenance Checks

Before publishing a build:

- Quit any running instance and rebuild from the repository root using the [usage guide](usage-guide.md#build-the-app). The build script replaces the previous local app bundle after its prerequisite checks; a separate manual deletion is unnecessary. Launch only after the script reports success.
- Confirm the app opens and the menu-bar controls remain responsive.
- Test the trail across displays with different scaling settings.
- Verify the repository contains no generated app bundle or local settings.
- Check that quitting the app leaves no lingering background process.
- Confirm switching macOS Spaces does not leave stale trail artifacts behind.
- Verify sleep and wake do not duplicate the renderer or menu-bar item.
- After a display-layout change, follow the [relaunch procedure](usage-guide.md#known-behavior) and verify overlay alignment again.

## Planned feature checks

The current source offers a fixed trail and Quit, with no persisted preferences or automatic display refresh. Keep these checks pending until the relevant feature is implemented:

- Confirm disabling the effect releases its rendering resources promptly.
- Verify reduced-motion settings produce a predictable, non-distracting fallback.
- Confirm launch-at-login behavior matches the visible preference after an app update.
- Verify any newly required accessibility or screen permissions have a clear, reversible fallback.
- Confirm resetting preferences restores documented defaults without requiring a reinstall.
- Confirm automatic display refresh removes overlays for disconnected displays.
