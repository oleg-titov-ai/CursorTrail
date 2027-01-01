# Maintenance checklist

After macOS or Xcode updates, rebuild from a clean checkout and verify the fixed trail, status-and-Quit menu, and multi-display behavior. The [current source](../CursorTrail.swift) has no settings persistence, enable/disable control or launch-at-login option; checks for those behaviors below are future-feature criteria.

Confirm the trail remains usable with reduced motion and increased contrast accessibility settings enabled.

Measure idle CPU use with the pointer stationary and compare it with a moving-pointer sample under the same display layout. The current timer continues sampling at a nominal 60 Hz even when the pointer stops, so do not claim idle rendering stops; record observed resource usage rather than an assumed target.

Test pointer transitions between displays with different scaling settings to catch trail jumps or clipping.

Launch from a fresh build before release to confirm the fixed defaults are usable and no previous local configuration is required.

Record any macOS permission prompts actually observed during a local launch test; do not assume a permission is required or change unrelated permissions. If a later revision explicitly requires one, verify recovery after denial and re-granting in a controlled local test.

After one sleep-and-wake cycle, confirm the fixed trail resumes correctly.

After disconnecting, reconnecting or changing the relative arrangement of displays, quit and relaunch as described in the [usage guide](usage-guide.md#known-behavior). Check trail alignment and edge clipping on each connected display after relaunch. Automatic restoration without relaunch is a future-feature check.

Confirm rapid pointer movement does not cause unbounded trail growth or sustained CPU usage after movement stops.

## Future-feature checks

Run these only after the corresponding controls exist:

- Confirm the app exits cleanly without leaving a background process after disabling launch at login.
- Confirm saved settings remain unchanged after sleep and wake.
- Verify repeated enable/disable cycles do not leave stale visual artifacts, duplicate overlay windows or sustained increases in idle CPU usage.
