# Product Overview

## What CursorTrail Is

CursorTrail is a lightweight native macOS utility that adds a smooth visual trail behind the mouse cursor.

The project recreates a nostalgic desktop effect in a modern menu-bar application with a small source footprint and no third-party package dependencies. The [build script](../build.sh) still requires the macOS Swift compiler and Apple system frameworks; minimal resource usage is a design goal, not a measured CPU or memory benchmark.

## User Experience

```text
Launch CursorTrail
      ↓
menu-bar icon appears
      ↓
move the mouse
      ↓
transparent overlay draws fading trail
```

## Product Principles

- native macOS implementation;
- minimal resource usage as a design goal;
- no accounts or cloud services;
- no analytics or tracking;
- no third-party package dependencies (the build uses macOS system frameworks);
- no persisted trail preferences in the current version;
- simple build process.

## Main Features

- fixed blue fading-dot trail;
- menu-bar status and Quit action;
- click-through overlays for screens present at launch;
- ad-hoc local signing during build.

## Technical Design

CursorTrail uses:

- Swift;
- AppKit APIs through the `Cocoa` import;
- QuartzCore linked by the build script (the current Swift source does not import it or call it directly);
- `NSStatusItem` for menu-bar status and Quit;
- a transparent overlay window per screen at launch;
- custom drawing and a nominal 60 Hz timer; on each tick, pointer samples older than 0.5 seconds are discarded.

The current [`CursorTrail.swift`](../CursorTrail.swift) keeps recent pointer coordinates and timestamps in memory, converts them to each overlay's local coordinates, and renders 12-point blue dots with fading opacity. The timer rate is a target, not a measured frame-rate guarantee.

## Portfolio Value

The repository demonstrates:

- native macOS development;
- periodic pointer-position sampling and menu actions;
- custom rendering;
- transparent window management;
- menu-bar application design;
- shell-based application packaging.

## Possible Product Evolution

The following capabilities are planned rather than implemented in the current source: selectable styles, trail length and opacity, an enable/disable control, saved preferences, and display-topology refresh.

1. launch at login;
2. custom colors;
3. more trail shapes;
4. a dedicated settings window;
5. signed and notarized release builds;
6. DMG packaging;
7. accessibility-focused visual presets.

## Privacy

CursorTrail runs locally and does not use accounts, tokens, remote servers, analytics, or external APIs. Recent pointer samples are transient rendering state; the current source does not write them to disk or transmit them. No saved cursor history is needed for the effect.
