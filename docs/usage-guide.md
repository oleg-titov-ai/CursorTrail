# Usage Guide

This guide explains the basic CursorTrail workflow for users and reviewers.

## Build the App

Quit any running CursorTrail instance, then run the build script from the repository root.

```bash
chmod +x build.sh
./build.sh
```

The build script replaces the previous local `CursorTrail.app` bundle and verifies its ad-hoc signature. Proceed to launch only after the script reports a successful build.

## Launch

Open the generated app bundle from Finder or with the macOS `open` command.

CursorTrail is a menu-bar app. It does not open a normal application window.

## Menu Controls

The menu-bar menu contains controls for:

- enabling or disabling the trail;
- selecting trail length;
- selecting trail style;
- selecting opacity;
- quitting the app.

## Recommended First Test

1. Build the app.
2. Launch the app.
3. Enable the trail.
4. Choose the Classic style.
5. Set length to Medium.
6. Set opacity to High.
7. Move the cursor across normal desktop windows.

## Known Behavior

The trail may not appear above every fullscreen app, game, or protected macOS surface. This limitation is expected for a lightweight overlay-window utility.

## Resetting Preferences

CursorTrail stores settings locally using UserDefaults. Rebuilding the app replaces the app bundle but does not intentionally reset the saved preferences.

To restore the default options, quit CursorTrail from the menu bar, then run:

```bash
defaults delete com.local.cursortrail
```

This removes saved CursorTrail preferences, including customized trail length, style, and opacity. Launch CursorTrail again to test the default options.

## Privacy

CursorTrail runs locally and does not use accounts, analytics, external APIs, cloud services, or remote servers.
