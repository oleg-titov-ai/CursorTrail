# Usage Guide

This guide explains the basic CursorTrail workflow for users and reviewers.

## Build the App

Quit any running CursorTrail instance, then run the build script from the repository root.

```bash
chmod +x build.sh
./build.sh
```

The build script replaces the previous local `CursorTrail.app` bundle and verifies its ad-hoc signature. After its prerequisite checks, it removes the previous bundle before compiling; a failed build may therefore leave a partial bundle rather than the previous working app. Proceed to launch only after the script reports a successful build. If the bundle does not launch, recheck its metadata and signature from the repository root:

```bash
plutil -lint CursorTrail.app/Contents/Info.plist
codesign --verify --deep --strict CursorTrail.app
```

These checks validate local bundle metadata and signature integrity only; they do not establish notarization or runtime compatibility. Keep any troubleshooting output with machine-specific paths local.

## Launch

Open the generated app bundle from Finder or run the following command from the repository root:

```bash
open CursorTrail.app
```

CursorTrail is a menu-bar app, not a regular Dock application. The build sets `LSUIElement` to true and the source selects the accessory activation policy; look for the menu-bar status item rather than a normal application window or Dock icon.

## Menu Controls

The current checked-in [`CursorTrail.swift`](../CursorTrail.swift) creates a menu-bar status item and a Quit action. The trail is enabled automatically with a fixed blue, fading-dot appearance; length, style, opacity, and enable/disable menu controls are planned options rather than controls in this revision.

## Recommended First Test

1. Build the app.
2. Launch the app and confirm the menu-bar status item appears.
3. Move the cursor across normal desktop windows and observe the fading trail.
4. Stop moving the cursor and confirm the older trail fades while a dot remains near the stationary pointer. The source samples pointer position continuously, with a nominal 60 Hz timer and a 0.5-second point lifetime; these constants describe the implementation, not measured frame-rate performance.
5. Confirm clicks still reach the underlying windows. If multiple displays are available, launch with the final layout already configured, move the pointer between displays (including a display arranged left of or below the primary display if applicable), and check trail alignment and click-through on each. Record the layout, not pointer coordinates.
6. Select Quit and confirm the trail and menu-bar icon disappear. Relaunch once and repeat the check to catch leftover or duplicate overlays.

## Known Behavior

The trail may not appear above every fullscreen app, game, or protected macOS surface. This limitation is expected for a lightweight overlay-window utility. The overlay windows request `.canJoinAllSpaces` and `.stationary`; for a local compatibility check, switch between two ordinary desktop Spaces and verify the trail alignment and click-through in each. These window flags are not evidence of compatibility with fullscreen or protected surfaces.

Overlays are created for the displays present at launch. If a monitor is connected, disconnected, or rearranged while CursorTrail is running, quit from the menu bar and reopen `CursorTrail.app` to rebuild the overlay layout. Automatic display-topology refresh is not implemented in the current revision.

## Resetting Preferences

The current source does not load or save custom trail preferences. No preference reset is required to test the fixed default appearance. If configurable settings are added in a future revision, document their storage and reset procedure alongside the new controls.

## Privacy

CursorTrail runs locally and does not use accounts, analytics, external APIs, cloud services, or remote servers. The current source keeps sampled pointer coordinates and timestamps in memory to draw the fading trail, pruning samples older than 0.5 seconds on each timer tick; it does not write or transmit a pointer-activity history.
