# Maintenance checklist

After macOS or Xcode updates, rebuild from a clean checkout and verify the trail, menu-bar controls, saved settings, and multi-display behavior.

Confirm the trail remains usable with reduced motion and increased contrast accessibility settings enabled.

Measure idle CPU use with the pointer stationary and compare it with a moving-pointer sample under the same display layout. The current timer continues sampling at a nominal 60 Hz even when the pointer stops, so do not claim idle rendering stops; record observed resource usage rather than an assumed target.

Confirm the app exits cleanly without leaving a background process after disabling launch at login.

Test pointer transitions between displays with different scaling settings to catch trail jumps or clipping.

Launch once with a clean preferences profile before release to confirm defaults are usable and no old local state is required.

Revoke and re-grant the required macOS permission once before release to verify the app recovers without reinstalling or losing preferences.

After one sleep-and-wake cycle, confirm the trail resumes correctly and saved settings remain unchanged.

After disconnecting, reconnecting or rearranging displays, quit and relaunch as described in the [usage guide](usage-guide.md#known-behavior). Automatic restoration without relaunch is a future-feature check.

Confirm the trail remains aligned after changing the relative arrangement of connected displays.

Verify disabling and re-enabling the trail does not leave stale visual artifacts on any connected display.

Confirm rapid pointer movement does not cause unbounded trail growth or sustained CPU usage after movement stops.

Verify repeated enable/disable cycles do not create duplicate overlay windows or steadily increase idle CPU usage.
