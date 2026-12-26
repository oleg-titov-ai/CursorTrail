# CursorTrail 🖱️✨

**CursorTrail** is a tiny nostalgic macOS menu-bar app that adds a smooth fading trail behind your mouse cursor — inspired by the classic Windows 2000s cursor trail effect.

**CursorTrail** — маленькое menu-bar приложение для macOS, которое добавляет плавно исчезающий «шлейф» за курсором мыши, как в старых версиях Windows. Простая визуальная утилита без внешних зависимостей.

> The app is a local visual utility and does not record or transmit cursor activity.

---

## 🇷🇺 Описание на русском

CursorTrail рисует аккуратный шлейф за курсором поверх окон macOS. Приложение живёт в menu bar, не мешает кликам, не требует токенов, аккаунтов, серверов или внешних библиотек.

Проект сделан как простой pet-project / portfolio-project: один файл Swift, один скрипт сборки и понятная инструкция запуска.

---

## 📸 Preview / Скриншоты

### Trail effect / Эффект шлейфа

![CursorTrail classic trail](docs/screenshots/preview-trail-classic.png)

![CursorTrail glow trail](docs/screenshots/preview-trail-glow.png)

### Menu bar controls / Меню приложения

![CursorTrail menu](docs/screenshots/preview-menu.png)

> Put screenshots into `docs/screenshots/` with the exact filenames shown above.  
> Скриншоты нужно класть в `docs/screenshots/` с такими же именами файлов.

---

## ✨ Features / Возможности

- 🖱️ Smooth fading cursor trail / плавный шлейф за курсором
- 🧊 Classic nostalgic Windows-style effect / ностальгический эффект как в Windows 2000-х
- 🔵 Fixed blue fading-dot trail / синий затухающий шлейф из точек
- 🖥️ Overlays for displays present at launch / оверлеи для экранов при запуске
- 📌 Menu-bar status and Quit action / значок в menu bar и выход
- 🚫 No external dependencies / без внешних зависимостей
- ⚡ Lightweight native macOS app / лёгкое нативное приложение

Planned, not present in the current Swift implementation: selectable trail styles, length, opacity, enable/disable control, and saved preferences. / Планируются: выбор стиля, длины и прозрачности, переключатель эффекта и сохранение настроек.

---

## 📦 Project structure / Структура проекта

```text
CursorTrail/
├── CursorTrail.swift
├── build.sh
├── README.md
├── LICENSE
├── .gitignore
└── docs/
    └── screenshots/
        ├── preview-trail-classic.png
        ├── preview-trail-glow.png
        └── preview-menu.png
```

---

## 🛠️ Requirements / Требования

You only need Apple Command Line Tools:

```bash
xcode-select --install
```

Нужны только Command Line Tools от Apple. Полный Xcode не обязателен.

The build script declares macOS 11.0 in the bundle's `LSMinimumSystemVersion`. This metadata alone does not establish runtime compatibility; record the actual macOS version and architecture for each build and launch check.

Скрипт указывает macOS 11.0 в метаданных приложения, но это не подтверждает совместимость. При проверке сборки и запуска фиксируйте фактическую версию macOS и архитектуру.

---

## 🚀 Build and run / Сборка и запуск

Clone the repository:

```bash
git clone https://github.com/oleg-titov-ai/CursorTrail.git
cd CursorTrail
```

Build the app:

```bash
chmod +x build.sh
./build.sh
```

The build script removes the previous local `CursorTrail.app` bundle before compiling a fresh one.

For release checks, run the build twice and confirm the second clean rebuild succeeds without relying on stale artifacts.

Run it:

```bash
open CursorTrail.app
```

После запуска в правой части menu bar появится иконка CursorTrail.

---

## ⚙️ Menu options / Меню

CursorTrail lives in the macOS menu bar.

The current menu shows a status item and Quit. See the [usage guide](docs/usage-guide.md) for a first-use check, the [product overview](docs/product-overview.md) for current scope, and the [release checklist](docs/release-checklist.md) for build and compatibility verification.

В текущей версии меню показывает статус и пункт Quit.

---

## 🔐 Permissions / Разрешения

CursorTrail does not use accounts, passwords, tokens, servers, analytics or external APIs.

CursorTrail не использует аккаунты, пароли, токены, серверы, аналитику или внешние API.

---

## 🧠 How it works / Как это работает

The app uses standard macOS APIs:

- Swift
- AppKit / Cocoa
- QuartzCore
- NSStatusItem
- transparent overlay window
- custom drawing

Приложение написано максимально просто: один Swift-файл, menu-bar интерфейс и прозрачные окна для отрисовки.

---

## 🧪 Known limitations / Ограничения

- The trail may not appear over some fullscreen apps or games.
- Behavior can vary depending on macOS fullscreen Spaces.
- The app is locally signed with ad-hoc signing during build, not with a paid Apple Developer certificate.

На русском:

- В некоторых полноэкранных приложениях или играх шлейф может не отображаться.
- Поведение может отличаться в fullscreen Spaces macOS.
- Приложение подписывается локальной ad-hoc подписью, а не платным Apple Developer сертификатом.

---

## 🧹 Uninstall / Удаление

Quit CursorTrail from the menu bar, then remove the app:

```bash
rm -rf CursorTrail.app
```

The current source does not persist custom trail preferences, so no preference reset is required.

---

## 🗺️ Roadmap / Идеи для развития

- [ ] Custom trail colors / свои цвета шлейфа
- [ ] More trail shapes / больше форм
- [ ] Launch at login / автозапуск
- [ ] Settings window / отдельное окно настроек
- [ ] Signed release build / подписанный релиз
- [ ] DMG installer / DMG-установщик

---

## 🤝 Contributing

Pull requests are welcome.

The goal is to keep this project simple, readable and dependency-free.

---

## 📄 License

MIT License.

Feel free to use, modify and share.

## Maintenance checklist / Проверки обслуживания

These are checks to perform, not a tested compatibility matrix. For each manual check, record the app commit, macOS version, relevant display or device setup, and observed result; mark unavailable configurations as untested without recording pointer activity.

Maintenance note: smoke-test the trail after moving the cursor between displays with different scaling settings.

Maintenance note: confirm the menu-bar icon remains usable after waking the Mac from sleep.

Maintenance note: verify saved opacity and trail-style settings survive an application restart.

Maintenance note: confirm the trail remains visible when macOS Increase Contrast is enabled.

Maintenance note: verify the documented uninstall steps remove both the app bundle and saved settings cleanly.

Maintenance note: verify connecting or disconnecting an external display does not leave stale trail overlays on removed screens.

Maintenance note: confirm disabling the trail clears any visible overlay immediately without restarting the app.

Maintenance note: verify changing the primary display while the app is running keeps the trail aligned with the cursor.

Maintenance note: confirm cursor alignment remains correct after changing display scaling without restarting the app.

Maintenance note: smoke-test entering and leaving fullscreen Spaces to confirm overlays recover correctly.

Maintenance note: verify the menu-bar controls remain responsive after a display sleep/wake cycle.

Maintenance note: when Launch at Login is implemented, verify it starts only one app instance and preserves saved settings.

Maintenance note: confirm a clean build still succeeds after updating macOS Command Line Tools before publishing a release.

Maintenance note: verify quitting from the menu bar removes all overlay windows immediately and leaves no visible trail artifacts.

Maintenance note: verify switching rapidly between multiple Spaces does not leave duplicate overlay windows behind.

Maintenance note: verify saved trail settings still apply correctly after restarting the app with a different display arrangement.

Maintenance note: regression-test connecting a second display after launch and confirm no duplicate trail overlays are created.

Maintenance note: verify disconnecting and reconnecting the same external display rebuilds overlay state without leaving an orphaned window.

Maintenance note: verify rearranging display positions in System Settings keeps overlay coordinates aligned without restarting the app.

Maintenance note: after display hot-plug events, confirm the saved trail style and opacity remain unchanged while overlays are rebuilt.

Maintenance note: verify repeated enable/disable cycles do not accumulate hidden overlay windows or increase idle CPU usage.

Maintenance note: verify quitting and relaunching the app restores exactly one menu-bar item and no stale overlay windows.

Maintenance note: after waking from sleep with a changed monitor layout, verify overlays are rebuilt once and remain aligned to the active displays.

Maintenance note: after disconnecting the primary external display, confirm the trail migrates cleanly to the remaining active screen without stale coordinates.

Maintenance note: verify launching with only one active display creates exactly one correctly aligned overlay and no duplicate window state.

Maintenance note: after reconnecting displays in a different order, confirm exactly one overlay is recreated per active screen and old screen references are discarded.

Maintenance note: verify stale display callbacks from an older screen snapshot cannot recreate or realign overlays after a newer topology has settled.

Maintenance note: coalesce duplicate display-change notifications so one settled topology produces one reconciliation pass and one stable overlay set.

Maintenance note: after a coalesced display refresh, verify overlay count equals the current active-screen count before accepting cursor-alignment results.

Maintenance note: after disable or quit, trigger a queued display-change callback and verify it creates no overlays or menu-bar items.

Maintenance note: verify a failed overlay refresh preserves the last valid display state until a later refresh succeeds.

Maintenance note: verify a clean rebuild removes stale app output before accepting the generated bundle for a portfolio demo.

Maintenance note: after quitting, verify a queued display-refresh callback creates no overlay windows or menu-bar item.

Maintenance note: verify repeated display-change callbacks coalesce into one settled overlay refresh.

Maintenance note: after disconnecting the primary display, verify the trail migrates to the remaining screen without stale overlay coordinates.

Maintenance note: verify launching with one active display creates exactly one aligned overlay and no duplicate window state.

Maintenance note: after a display-topology change and app relaunch, verify saved trail settings restore without duplicate overlays.

Maintenance note: verify rapid trail-style changes do not accumulate hidden layers or increase idle CPU usage.

Maintenance note: verify rapid enable/disable cycles leave zero hidden overlay windows when the trail is disabled.

Maintenance note: document how overlay resources are released after display-topology changes and verify no stale windows remain.

Maintenance note: verify DPI changes preserve trail scaling while releasing overlays created for the previous display configuration.

Maintenance note: verify multi-monitor layouts with negative desktop coordinates keep the trail aligned and fully removable.

Maintenance note: document trail visibility behavior under high-contrast and reduced-motion accessibility settings.

Maintenance note: verify sleep and wake cycles release stale overlay resources before rebuilding the active trail.

Maintenance note: verify crash recovery cannot leave an invisible click-through overlay active after restart.

Maintenance note: verify a global-hotkey registration failure leaves the application usable and creates no overlay windows.

Maintenance note: verify remote-desktop and user-session transitions remove stale overlays before restoring the trail.

- Verify that quitting from the macOS menu bar stops pointer-event monitoring and removes every active overlay.

- Document the expected behavior when pointer-event monitoring is interrupted by a macOS session lock or user switch; manually test lock, unlock, and fast-user-switch transitions to record whether sampling pauses, stale overlays clear, and menu-bar controls recover, without storing pointer coordinates or claiming behavior beyond the tested macOS version.

- Document how the application restores user preferences when the saved configuration is missing or malformed; use a disposable macOS preferences domain with missing, invalid, and outdated fields to record observed defaults, preserved valid settings, and menu-bar usability without altering an existing user's preferences.

- Document the fallback behavior when the preferred overlay rendering mode is unavailable on the current display.

- Document how multi-monitor coordinate changes are handled while an overlay is already active; manually rearrange and disconnect a secondary display on a disposable macOS profile, recording trail alignment, stale overlay cleanup, and menu-bar responsiveness without storing pointer coordinates or claiming untested layout support.

- Document how overlay cleanup is verified when the application exits during a display reconfiguration; manually quit while a secondary display is connecting or disconnecting, then record remaining windows, trail artifacts, menu-bar state, and relaunch behavior on a disposable macOS profile without storing pointer coordinates.

- Document how cursor-trail state is reset when the active pointing device changes during a session.

- Document how the application behaves when pointer sampling temporarily stops during system resume; manually test sleep and wake on a disposable macOS profile, recording whether stale trail points clear, sampling resumes, and menu-bar controls remain usable without storing pointer coordinates or claiming results for untested systems.

- Document observed handling of out-of-range trail duration and opacity in a disposable macOS test profile; record fallback, clamping, or rejection and whether valid saved settings remain intact, marking untested cases explicitly without changing a user's existing preferences.

- Document how settings changes are applied when multiple application instances are started accidentally; manually launch a second instance in a disposable macOS profile and record ownership of menu-bar controls, preference writes, overlay cleanup, and final saved settings without changing an existing user's configuration.

- Document how the application responds when the saved display identifier is no longer available; use a disposable macOS preferences domain and disconnected secondary display to record observed fallback, overlay cleanup, settings preservation, and menu-bar usability without altering an existing user's preferences or claiming automatic display selection.

- Document whether trail rendering changes under macOS Low Power Mode; manually compare available modes with identical trail settings, record observed continuity and menu responsiveness, restore the original setting, and mark unsupported or untested modes without implying automatic adaptation or measured energy savings.

- Document how active overlays recover after a graphics-device reset or display-driver restart.

- Document how overlay state is rebuilt when the graphics device changes during an active user session.

- Document expected trail behavior on high-refresh-rate and variable-refresh displays; manually compare the same trail settings at supported display refresh settings, record macOS version, display mode, and observed continuity, then restore the original setting and mark untested modes explicitly without claiming frame-rate guarantees.

- Document trail contrast and rendering behavior when a display switches between SDR and HDR modes; manually compare visibility and opacity on supported macOS hardware, record display and OS details, restore the original mode, and mark unavailable HDR testing explicitly without claiming color equivalence.

- Document trail alignment when the pointer crosses displays with different per-monitor DPI settings; manually cross mixed-scale macOS displays with offset origins to check cursor-to-trail alignment at each edge, recording layout and scale without storing pointer coordinates or claiming untested arrangements work.

- Document overlay rebuilding when a display rotates or changes orientation during an active trail; manually rotate a supported external display on macOS to record overlay bounds, trail alignment, and stale-point clearing, restoring the original orientation and marking unavailable hardware untested.

- Document expected trail behavior when a full-screen application captures or confines pointer input; manually enter and leave an available macOS full-screen app to record overlay visibility, pointer confinement, and trail reset, without bypassing input capture or claiming untested game compatibility.

- Document whether the running app responds to macOS Reduce Motion changes; manually toggle the preference to record trail visibility and animation, restore the original setting, and mark unchanged or untested behavior explicitly rather than implying automatic accessibility adaptation.

- Document event-coalescing expectations for high-polling-rate pointing devices to keep trail rendering stable; manually compare available device rates on macOS, recording visible continuity and input interference while marking unavailable rates untested and avoiding claims of coalescing support without implementation evidence.

- Document suspend-and-resume behavior so stale pointer samples are discarded after system sleep; manually sleep and wake a macOS session with an active trail to record whether overlays clear and rendering resumes without replaying pre-sleep points, noting hardware and OS version without storing pointer samples.

- Document whether the current renderer exposes a testable hardware-acceleration fallback; record the applicable macOS rendering path and any safely reproducible failure, marking unavailable tests explicitly and avoiding claims of automatic software fallback without implementation evidence.

- Document session-switch behavior so trail state and cached pointer samples reset between operating-system users; manually switch between two disposable macOS accounts to record overlay isolation and stale-trail clearing on return without collecting either user's pointer coordinates.

- Document screen-lock behavior so visible trail overlays and cached pointer samples are cleared promptly; manually lock and unlock a macOS session with a visible trail to record disappearance and absence of stale-point replay, noting observed behavior without retaining pointer samples.

- Document expected trail scaling and reset behavior when entering or leaving a remote-desktop session; manually compare local, connected, and disconnected macOS sessions to record overlay visibility and stale-trail cleanup, marking unsupported paths explicitly without claiming untested remote-input support.

- Document keyboard-only controls and visible focus behavior for toggling or configuring the trail; manually navigate the macOS menu-bar controls and settings with the keyboard to record reachable actions, focus visibility, and any unavailable paths without claiming untested shortcut support.

- Document expected behavior when pointer-acceleration settings change during an active session; manually compare trail continuity before and after an available macOS pointer-setting change, record hardware and OS version, and restore the original setting without collecting pointer samples.

- Document trail scaling when the pointer crosses monitors with different DPI settings during an active session; manually cross a mixed-scale display boundary in both directions on macOS and record apparent trail width, discontinuities, and display scale settings without storing pointer coordinates.

- Document trail-state recovery when a monitor is connected or disconnected during an active session; manually detach and reconnect a secondary display on macOS to record trail clearing, coordinate rebinding, and absence of orphan overlays without storing pointer coordinates.

- Document contrast and visibility expectations when the operating-system theme changes during a session; manually switch macOS light and dark appearance with a trail active and record visibility, opacity, and whether existing points refresh without changing the saved style.

- Document rendering behavior under macOS Low Power Mode, including any intentional frame-rate reduction; manually compare normal and low-power sessions for trail cadence, visibility, and input responsiveness, recording hardware and macOS version without claiming unmeasured performance.

- Document visual consistency expectations when display color profiles change during an active session; manually compare trail visibility and opacity before and after a profile switch, recording macOS and display details without claiming identical color rendering.

- Document trail reset and continuity when users switch between multiple pointing devices in one session; manually alternate a mouse and trackpad on macOS and record whether existing points persist, reset, or blend, without storing pointer coordinates.

- Document whether pen and tablet input events participate in the trail or are intentionally ignored; use a manual mouse-versus-pen check to record device type, macOS version, trail visibility, and any input interference without storing pointer samples.

- Document trail reset behavior when switching between macOS Spaces; manually switch between two desktops and record trail visibility, stale overlays, and menu-bar responsiveness, without asserting full-screen support or recording pointer samples.

- Document which user settings persist across application restarts while pointer samples and active trail state are cleared; manually compare style, length, and opacity before and after a menu-bar quit and relaunch, recording whether an old trail briefly reappears.

- Document whether operating-system permission changes affect pointer sampling; record observed trail and menu-bar behavior in a manual check, marking permission-specific steps not applicable if the app requires no such permission.

- Document remote-desktop pointer-sampling limitations using a local-versus-remote manual check; record the macOS version, trail responsiveness, and menu-bar usability without claiming an unverified fallback mechanism.

- Document settings and runtime-state behavior across an application update and first relaunch; manually compare two disposable macOS builds to verify saved style preferences are preserved while pointer samples and stale overlays are cleared, marking the path untested when a prior build is unavailable.

- Document trail behavior while macOS accessibility zoom is enabled or toggled during a session; manually record overlay alignment, scaling, stale-point clearing, and menu-bar usability with disposable settings, restore the prior preference, and avoid storing pointer coordinates.

- Document whether the trail overlay appears in macOS screenshots and screen recordings; perform a manual disposable capture check to record observed visibility and privacy expectations, delete test captures afterward, and avoid claiming capture exclusion unless it is verified.

- Document trail and menu-bar behavior when macOS Stage Manager is enabled or toggled during an active session; manually record overlay visibility, window transitions, stale-point clearing, and input responsiveness, restoring the prior desktop setting without retaining pointer coordinates.

- Document trail visibility and saved-style behavior when macOS color inversion is enabled or toggled during a session; manually record color, opacity, stale-point clearing, and menu-bar usability, restore the prior accessibility setting, and avoid claiming unchanged color rendering without observation.

- Document menu-bar control availability on Mac displays with a notch and with menu-bar auto-hide enabled; manually record icon reachability, overlay continuity, stale-point clearing, and keyboard access, restoring prior desktop settings without storing pointer coordinates.

- Document trail behavior when display refresh rate changes or variable refresh is active during a session; manually record trail spacing, fade timing, stale-point clearing, and input responsiveness at supported rates, restoring the prior display setting without retaining pointer coordinates.

- Document trail behavior on virtual displays created by AirPlay, Sidecar, or screen mirroring; manually record pointer alignment, overlay lifecycle, stale-point clearing, and menu-bar access when connecting and disconnecting a supported target, restoring the prior display setup without retaining pointer coordinates.

- Document overlay behavior when the screen locks and unlocks while the trail is enabled; manually verify immediate clearing before lock, no stale coordinates on the lock screen, clean overlay recreation after unlock, and preservation of saved style without retaining pointer history.

- Document trail and overlay cleanup during macOS fast user switching and logout; manually verify the prior session leaves no visible points or active overlays on another user's desktop, recreates only one overlay after return, and preserves style settings without sharing pointer history.

- Document runtime behavior when macOS Accessibility or Input Monitoring permission is revoked while the trail is active; manually verify immediate capture shutdown, overlay and stale-point clearing, a non-sensitive recovery prompt, and clean resumption only after permission is restored.

- Document behavior when an application or macOS temporarily hides the system cursor; manually verify trail suppression or clearing, restoration without stale points when the cursor reappears, menu-bar control availability, and no retention of hidden pointer positions.

- Document trail alignment and spacing when macOS pointer acceleration or tracking speed changes during a session; manually compare supported settings, verify absolute cursor alignment and stale-point clearing, restore the prior preference, and avoid retaining movement samples.

- Document pointer alignment and overlay bounds on macOS displays rotated to supported portrait or inverted orientations; manually cross display edges, change rotation while running, verify stale-point clearing and menu access, restore the original layout, and retain no pointer coordinates.

- Document trail alignment and visibility when the macOS pointer-size accessibility setting changes during a session; manually compare supported sizes, verify overlay offset, spacing, stale-point clearing, and menu-bar control access, restore the prior setting, and retain no pointer coordinates.

- Document trail and menu-bar behavior when a MacBook enters or exits clamshell mode with an external display; manually verify display rebinding, pointer alignment, stale-point clearing, saved-style persistence, and one active overlay, restoring the original setup without retaining pointer coordinates.

- Document interaction with the macOS “Shake mouse pointer to locate” accessibility feature; manually verify temporary pointer enlargement does not offset, duplicate, or retain trail points, record overlay and menu-bar behavior, restore the prior setting, and keep no pointer coordinates.

- Document trail and menu-bar behavior during macOS Mission Control entry, overview navigation, and exit; manually verify overlay visibility, pointer alignment, stale-point clearing, and single-overlay restoration across desktops, recording no pointer coordinates and leaving desktop arrangement unchanged.

- Document trail alignment when the active display's scaled resolution changes without disconnecting the monitor; manually compare supported resolutions, verify coordinate rebinding, stale-point clearing, menu-bar reachability, and saved-style persistence, restore the prior resolution, and retain no pointer coordinates.

- Document trail and menu-bar behavior when the macOS main display changes while multiple monitors remain connected; manually move the menu bar or primary-display designation, verify coordinate rebinding, stale-point clearing, control reachability, and one active overlay, restore the original layout, and retain no pointer coordinates.

- Document single-instance behavior when launch-at-login and a manual launch occur nearly simultaneously; manually verify only one menu-bar item, event sampler, and overlay remain active, stale points are cleared during handoff, saved style persists, and no pointer coordinates are retained.

- Document recovery when macOS disables the pointer event tap after a timeout or transient system load; manually verify bounded re-enablement, one active sampler and overlay, stale-point clearing, menu-bar responsiveness, and saved-style persistence without retaining pointer coordinates or entering a retry loop.

- Document settings migration across an application update that changes the preferences schema; manually verify supported old, current, malformed, and partially written settings produce one deterministic style, keep menu-bar controls reachable, clear transient trail points, and retain no pointer coordinates during migration.

- Document graceful behavior under macOS thermal pressure or sustained high CPU load; manually verify bounded sampling reduction, responsive menu-bar controls, one active overlay, stale-point clearing, and restoration of the saved style after recovery, while retaining no pointer coordinates or diagnostic event traces.

- Document behavior during click-and-drag operations across windows, Spaces, and displays; manually verify the overlay never intercepts input, trail points remain aligned, stale points clear after cancellation or drop, menu-bar controls stay reachable, and no pointer coordinates or dragged content are retained.

- Document trail and menu-bar behavior when the macOS screen saver starts, remains active, and exits; manually verify sampling and overlays pause as documented, stale points clear before restoration, one overlay resumes with the saved style, and no pointer coordinates are retained during the covered interval.

- Document behavior when a full-screen application or game captures, hides, or confines the pointer; manually verify the trail pauses or remains bounded as documented, the overlay never steals focus or input, stale points clear on release, menu-bar controls recover, and no pointer coordinates are retained.

- Document behavior when macOS accessibility or input-monitoring permission is revoked during a session; manually verify sampling stops promptly, overlays and stale points clear, menu-bar controls remain usable, reauthorization guidance reveals no pointer data, and one overlay resumes only after permission is explicitly restored.

- Document switching between multiple mice, trackpads, and pointing devices with different event rates; manually verify one aligned trail and overlay, bounded density, stale-point clearing at handoff, responsive menu-bar controls, and no persistence of device identifiers or pointer coordinates.

- Document behavior when a connected display rotates or changes its coordinate transform during a session; manually verify the trail remains aligned across portrait, landscape, mirrored, scaled, and mid-drag transitions, stale points clear before remapping, one overlay survives, and no pointer coordinates or display identifiers are retained.

- Document behavior when macOS Reduce Transparency changes during a session; manually verify trail visibility, overlay compositing, stale-point clearing, menu-bar readability, and restoration across enabled, disabled, and rapid-toggle cases, while retaining no pointer coordinates or accessibility-setting history.

- Document behavior while macOS Secure Input is active around password or credential entry; manually verify the trail never attempts to bypass protected input, remains paused or bounded as documented, clears stale points on transition, restores one overlay afterward, and retains no field metadata, application identity, or pointer coordinates.

- Document interaction with macOS Mouse Keys and other accessibility-driven pointer movement; manually verify one aligned trail, bounded sampling, non-intercepting overlays, stale-point clearing when the feature toggles, responsive menu-bar controls, and no retention of accessibility settings, key events, or pointer coordinates.

- Document trail alignment when the macOS pointer-size accessibility setting changes during a session; manually verify normal, enlarged, maximum, rapid-toggle, and restored sizes keep one correctly anchored trail, clear stale points before remapping, leave menu-bar controls responsive, and retain no accessibility-setting history or pointer coordinates.

- Document recovery after macOS App Nap or process suspension pauses rendering timers; manually verify stale points clear before resume, elapsed time does not create a long bridge, one overlay and the saved style return, menu-bar controls remain responsive, and no pointer coordinates or suspension diagnostics are retained.

- Document pointer handoff through macOS Universal Control between the Mac and another device; manually verify the trail stays confined to supported Mac displays, clears stale points when the pointer leaves or returns, restores one aligned overlay and saved style, never intercepts input, and retains no device identifiers or pointer coordinates.

- Document interaction with macOS Switch Control or dwell-based pointer movement; manually verify one aligned trail, bounded density, stale-point clearing when control mode changes, non-intercepting overlays, responsive menu-bar controls, and no retention of switch events, accessibility configuration, device identity, or pointer coordinates.

- Document interaction with macOS Head Pointer accessibility control; manually verify camera-driven movement keeps one aligned trail with bounded density, clears stale points when tracking starts or stops, leaves overlays non-intercepting and menu-bar controls responsive, and retains no camera data, accessibility configuration, or pointer coordinates.

- Document interaction with macOS Voice Control pointer commands; manually verify spoken movement and click-grid actions keep one aligned trail with bounded density, clear stale points when control mode changes, leave overlays non-intercepting and menu-bar controls responsive, and retain no voice data, command history, accessibility configuration, or pointer coordinates.

- Document interaction with macOS Hot Corners and corner-triggered desktop actions; manually verify rapid pointer entry and exit keeps one bounded aligned trail, clears stale points across Space or desktop transitions, leaves overlays non-intercepting and menu-bar controls responsive, and retains no Hot Corner configuration or pointer coordinates.

- Document behavior during macOS Screen Sharing or other remote-desktop sessions; manually verify local and remotely driven pointer movement produces at most one aligned bounded trail, clears stale points when the session connects or disconnects, leaves overlays non-intercepting and menu-bar controls responsive, and retains no remote-host identity or pointer coordinates.

- Document behavior when an application hides or replaces the macOS system pointer; manually verify hidden, restored, fullscreen-game, custom-cursor, rapid-toggle, and app-switch cases pause or bound the trail according to one stated rule, clear stale points before restoration, keep overlays non-intercepting, and retain no application identity or pointer coordinates.

- Document rendering under macOS Increase Contrast and color-filter accessibility settings; manually verify normal, increased-contrast, grayscale, color-tint, rapid-toggle, and restored cases keep the selected trail legible without obscuring content, preserve one aligned non-intercepting overlay, keep menu-bar controls responsive, and retain no accessibility-setting history or pointer coordinates.

- Document interaction with the macOS Zoom accessibility feature; manually verify full-screen, split-screen, picture-in-picture, rapid-toggle, and restored zoom modes keep one bounded trail aligned to the actual pointer, clear stale points before coordinate remapping, leave overlays non-intercepting and menu-bar controls reachable, and retain no zoom history or pointer coordinates.

- Document overlay behavior while macOS Notification Center or Control Center panels open and close; manually verify panel entry, scrolling, rapid-toggle, display-change, and restored cases keep one bounded aligned trail, never intercept panel input, clear stale points across window-level changes, keep menu-bar controls reachable, and retain no panel activity or pointer coordinates.

- Document interaction with Dock auto-hide and Dock magnification; manually verify hidden, revealed, magnified, edge-hover, rapid-toggle, display-move, and restored cases keep one bounded aligned trail, never block Dock input, clear stale points across window-level changes, keep menu-bar controls responsive, and retain no Dock settings or pointer coordinates.

- Document interaction with macOS desktop widgets; manually verify static, interactive, edit-mode, dragged, stacked, hidden, display-move, and restored cases keep one bounded aligned trail, never intercept widget input, clear stale points across layout changes, keep menu-bar controls responsive, and retain no widget content or pointer coordinates.

- Document interaction with macOS window tiling and layout changes; manually verify tiled, untiled, resized, dragged-between-displays, rapid-layout, app-switch, and restored cases keep one bounded aligned trail, never intercept window controls, clear stale points across coordinate changes, keep menu-bar controls responsive, and retain no window titles or pointer coordinates.

- Document interaction with macOS Picture-in-Picture windows; manually verify playing, paused, moved, resized, full-screen transition, rapid-toggle, and closed cases keep one bounded aligned trail, never intercept Picture-in-Picture controls, clear stale points across window-level changes, keep menu-bar controls responsive, and retain no media titles or pointer coordinates.

- Document behavior when macOS Game Mode activates or deactivates around a full-screen game; manually verify entry, active play, pointer capture, display switch, exit, rapid-toggle, and unsupported cases keep the trail bounded or paused as documented, never intercept game input, clear stale points on release, restore menu-bar controls, and retain no game titles or pointer coordinates.

- Document interaction with automatic menu-bar hiding in macOS; manually verify hidden, revealed, full-screen, display-switch, rapid-toggle, app-switch, and restored cases keep one bounded aligned trail, never block the menu-bar reveal edge or controls, clear stale points across window-level changes, keep app controls reachable, and retain no menu item names or pointer coordinates.

- Document interaction with the macOS application switcher; manually verify Command-Tab entry, repeated cycling, app activation, cancelled switching, full-screen app selection, display change, and exit cases keep one bounded aligned trail, never intercept keyboard or switcher input, clear stale points across focus changes, keep menu-bar controls responsive, and retain no application names or pointer coordinates.

- Document interaction with macOS Spotlight search; manually verify opening, typing, result navigation, cancelled search, app launch, display change, and dismissal cases keep one bounded aligned trail, never intercept Spotlight keyboard or pointer input, clear stale points across focus changes, keep menu-bar controls responsive, and retain no search queries, result names, or pointer coordinates.

- Document interaction with macOS Quick Look previews; manually verify opening, paging, resizing, media playback, full-screen preview, display change, and dismissal cases keep one bounded aligned trail, never intercept Quick Look keyboard or pointer controls, clear stale points across focus changes, keep menu-bar controls responsive, and retain no filenames, preview content, or pointer coordinates.

- Document interaction with macOS Show Desktop; manually verify reveal, restore, hot-corner activation, trackpad gesture, rapid-toggle, multiple displays, and full-screen transitions keep one bounded aligned trail, never block desktop or window input, clear stale points across focus and window-level changes, keep menu-bar controls responsive, and retain no desktop item names or pointer coordinates.

- Document interaction with macOS Launchpad where the feature is available; manually verify opening, page navigation, folder expansion, search, app launch, cancellation, and dismissal cases keep one bounded aligned trail, never intercept Launchpad keyboard or pointer input, clear stale points across focus changes, keep menu-bar controls responsive after exit, and retain no app names or pointer coordinates.

- Document pointer-trail behavior during macOS drag-and-drop operations; manually verify file, text, multi-item, cancelled, cross-display, app-switch, and failed-drop cases keep one bounded aligned trail, never intercept drag targets or modifier keys, clear stale points when the drag ends, keep menu-bar controls responsive, and retain no dragged item names or pointer coordinates.

- Document interaction with macOS context menus and secondary-click gestures; manually verify opening, submenu navigation, click-away dismissal, keyboard selection, cross-display placement, rapid reopen, and app-switch cases keep one bounded aligned trail, never intercept menu input, clear stale points after dismissal, keep menu-bar controls responsive, and retain no menu labels or pointer coordinates.

- Document interaction with macOS Force Click and pressure-sensitive trackpad gestures where supported; manually verify light-click, force-click, Look Up preview, cancelled gesture, rapid repeat, cross-display use, and unsupported-hardware cases keep one bounded aligned trail, never intercept the gesture or preview, clear stale points after dismissal, and retain no looked-up text or pointer coordinates.

- Document trail behavior during double-click, triple-click, and rapid multi-click input; manually verify text selection, window-title actions, file activation, cancelled sequences, cross-display clicks, changed click-speed settings, and app switching keep one bounded aligned trail, never intercept click counts or modifiers, clear stale points normally, and retain no selected text, file names, or pointer coordinates.

- Document trail alignment when macOS accessibility settings change pointer size or pointer color; manually verify default, enlarged, recolored, high-contrast, rapid-toggle, cross-display, and restored-setting cases keep one bounded trail anchored to the actual pointer hotspot, never alter system preferences, clear stale points after remapping, and retain no pointer samples or accessibility settings.

- Document interaction with macOS Dwell Control or equivalent hover-triggered accessibility actions where available; manually verify move-only, dwell-click, dwell-drag, cancelled dwell, toolbar interaction, cross-display use, and feature-disabled cases keep one bounded aligned trail, never trigger additional actions, clear stale points after mode changes, and retain no dwell settings or pointer coordinates.

- Document trail behavior when a Bluetooth mouse or trackpad disconnects and reconnects during use; manually verify idle disconnect, movement-time disconnect, reconnect, device switch, repeated reconnect, cross-display recovery, and unavailable-device cases clear stale points, keep one bounded aligned trail, never block input recovery, keep menu-bar controls responsive, and retain no device identifiers or pointer coordinates.

- Document trail behavior during vertical or horizontal scrolling and middle-button clicks; manually verify mouse-wheel, trackpad-momentum, shift-scroll, middle-click, auto-scroll, cross-display, and app-switch cases keep one bounded aligned pointer trail, never interpret scroll deltas as pointer positions, do not intercept application input, clear stale points normally, and retain no content or coordinates.

- Document trail behavior when macOS primary and secondary mouse-button assignments are swapped or customized; manually verify left-handed, default, secondary-click, click-drag, multi-button, device-switch, and restored-setting cases keep one bounded aligned trail, never reinterpret or intercept application clicks, keep menu-bar controls responsive, and retain no button events, device identifiers, or pointer coordinates.

- Document trail performance with pointing devices configured for high event or polling rates; manually verify low, typical, high, bursty, device-switch, cross-display, and restored-rate cases keep sampling and trail density bounded, preserve pointer alignment and responsive menu-bar controls, never drop application input intentionally, clear stale points normally, and retain no device identifiers, event timings, or pointer coordinates.

- Document overlay bounds on Mac displays with a camera notch, rounded corners, or other reserved screen areas; manually verify pointer movement near each edge, menu-bar interaction, full-screen transitions, scaled resolution, external-display handoff, arrangement changes, and restoration keep one aligned bounded trail, preserve control access, never draw assumptions from hidden coordinates, and retain no display identifiers or pointer positions.

- Document trail visibility when macOS Night Shift, True Tone, or automatic display appearance changes during a session; manually verify enabled, disabled, scheduled-transition, brightness-change, cross-display, full-screen, and restored-setting cases preserve pointer alignment, bounded density, readable saved styles, and responsive controls without altering system preferences or retaining display settings and pointer coordinates.

- Document trail and menu-bar control behavior when macOS automatically hides or reveals the menu bar; manually verify hidden, revealed, full-screen, rapid edge entry, secondary display, Space transition, and restored-setting cases keep one aligned bounded trail, preserve reliable control access, never intercept edge gestures or application input, clear stale points normally, and retain no display settings or pointer coordinates.

- Document trail behavior with graphics tablets or stylus devices that provide hover and pointer movement on macOS; manually verify hover, contact, button-click, pressure-change, device-switch, cross-display, unsupported-driver, and disconnect cases keep one aligned bounded trail, never intercept drawing input or retain pressure data, clear stale points normally, and store no device identifiers or pointer coordinates.

- Document trail visibility across static, dynamic, light, and dark macOS desktop backgrounds; manually verify background changes, appearance transitions, multiple Spaces, full-screen exit, external-display handoff, and restored settings keep one aligned bounded trail and readable controls, never inspect or retain wallpaper content, avoid changing system appearance automatically, and store no display identifiers or pointer coordinates.

- Document trail behavior with macOS three-finger drag or drag-lock accessibility settings; manually verify window-drag, item-drag, cancelled-drag, prolonged hold, cross-display movement, setting-toggle, unsupported-device, and restored-setting cases keep one aligned bounded trail, never intercept drag ownership or synthesize releases, clear stale points after cancellation, and retain no dragged content, gesture settings, or pointer coordinates.

- Document trail behavior with trackpad tap-to-click and secondary-click gestures; manually verify single-tap, two-finger-click, corner-click, click-drag, cancelled gesture, setting-toggle, external-device switch, and restored-setting cases keep one aligned bounded trail, never reinterpret or intercept application clicks, clear stale points normally, and retain no click events, gesture settings, or pointer coordinates.

- Document trail and menu-control behavior with macOS Full Keyboard Access enabled; manually verify keyboard focus traversal, menu activation, pointer movement during focus changes, setting-toggle, multiple displays, full-screen transitions, unsupported controls, and restored-setting cases keep one aligned bounded trail, preserve visible focus and reliable controls, never synthesize pointer events or intercept application shortcuts, and retain no accessibility settings or pointer coordinates.

- Document trail behavior during macOS screen-sharing or remote-desktop sessions; manually verify local-view, remote-view, session-connect, session-disconnect, resolution-change, full-screen, multiple-display, and restored-session cases keep one aligned bounded trail on the intended display, never transmit or retain pointer history beyond the active presentation path, avoid intercepting remote input, clear stale points at session boundaries, and store no host identifiers or pointer coordinates.

- Document trail behavior when macOS is running inside or alongside a virtual machine with pointer capture; manually verify guest-captured, host-released, full-screen, scaled-window, resolution-change, multiple-display, suspend-resume, and restored-session cases keep one aligned bounded trail in the intended coordinate space, never synthesize capture or release events, clear stale points at ownership changes, and retain no guest identifiers or pointer coordinates.

- Document trail alignment on external displays or TVs using overscan or underscan adjustment; manually verify default, overscanned, underscanned, scaled, mirrored, full-screen, reconnect, and restored-setting cases keep one bounded trail inside the visible desktop, preserve reliable menu access, never change display calibration automatically, clear stale points after geometry changes, and retain no display settings or pointer coordinates.

- Document trail behavior when macOS Spaces are reordered or a window moves between desktops; manually verify reordered-Spaces, drag-to-adjacent-Space, Mission-Control move, full-screen Space, multiple-display Spaces, rapid-switch, application-relaunch, and restored-layout cases keep one aligned bounded trail, clear stale points at coordinate-context changes, never move application windows or intercept gestures, and retain no Space identifiers or pointer coordinates.

- Document trail behavior when a full-screen application uses pointer lock or relative mouse input; manually verify lock-acquired, lock-released, application-switch, full-screen exit, permission-denied, external-display, rapid-toggle, and restored-session cases pause or bound the visible trail according to one stated rule, never synthesize absolute movement or intercept relative input, clear stale points before restoration, and retain no application identity or pointer coordinates.

- Document trail alignment when an application displays a custom cursor with a non-default visual hotspot; manually verify arrow, crosshair, oversized-image, animated-cursor, hidden-and-restored, full-screen, application-switch, and unsupported cases keep the trail anchored to the system-reported pointer position rather than image bounds, never inspect cursor artwork or intercept input, clear stale points on visibility changes, and retain no application identity or pointer coordinates.

- Document trail alignment on displays provided by third-party virtual-display drivers such as DisplayLink; manually verify connect, disconnect, scaled-resolution, rotated-display, mirrored-mode, full-screen, sleep-resume, and driver-unavailable cases keep one bounded trail in the reported desktop geometry, rebuild overlays without stale points, never change driver settings or claim untested support, and retain no display identifiers or pointer coordinates.

- Document trail alignment in low-resolution or pixel-doubled display modes; manually verify standard, low-resolution, scaled, mirrored, full-screen, runtime-mode-change, external-display handoff, and restored-setting cases keep one bounded trail aligned with the system-reported desktop coordinates, rebuild overlays without stale points, never change display settings automatically, and retain no display identifiers or pointer coordinates.

- Document trail alignment on rotated external displays; manually verify 0°, 90°, 180°, and 270° orientations, mixed portrait-landscape layouts, rotation while running, mirrored output, display handoff, and restored orientation keep one bounded trail aligned with system-reported desktop coordinates, rebuild overlays without stale points, never change display orientation automatically, and retain no display identifiers or pointer coordinates.

- Document trail behavior when an application or the system intentionally hides the cursor; manually verify video playback, text entry, pointer-idle hiding, full-screen apps, drag-in-progress, visibility restoration, app switching, and repeated hide-show cycles pause or clear the overlay according to one reviewed rule, resume without stale points, never force cursor visibility, and retain no application names or pointer coordinates.

- Document overlay recovery after display or system sleep; manually verify short display sleep, full system sleep, lid close-open, wake on another display, locked wake, display removal during sleep, repeated cycles, and restored layout discard stale trail points, rebuild one bounded overlay from current system coordinates, resume only after visibility is confirmed, never prevent sleep or unlock the session, and retain no display identifiers or pointer coordinates.

- Document trail alignment during AirPlay or other wireless-display connection changes; manually verify connect, disconnect, mirror, extend, latency spike, resolution renegotiation, primary-display handoff, and failed-session cases discard stale points and rebuild one bounded overlay from current system coordinates, tolerate temporary frame gaps without extrapolating movement, never initiate or modify wireless sessions, and retain no display identifiers or pointer coordinates.

- Document trail behavior when a game or creative application captures or confines the pointer; manually verify capture-start, relative-motion mode, edge confinement, drag-release, full-screen transition, app switch, capture loss, and repeated capture cycles pause or clear the overlay according to one reviewed rule, resume from current system coordinates without stale points, never synthesize or intercept input, and retain no application names or pointer coordinates.

- Document trail rendering during HDR enablement and color-mode transitions; manually verify SDR-to-HDR, HDR-to-SDR, external-HDR handoff, brightness change, color-profile switch, full-screen video, failed-mode-change, and restored-setting cases keep one bounded trail aligned with system coordinates, rebuild visual resources without stale frames, preserve readable contrast without changing display settings, and retain no display identifiers or pointer coordinates.

- Document trail behavior when required macOS permissions are revoked or restored while the app is running; manually verify initial denial, runtime revocation, partial permission, restored permission, stale authorization cache, app restart, repeated prompts, and managed-device restrictions stop capture and clear overlays safely, resume only after the operating system confirms access, never bypass or repeatedly solicit permission, and retain no application names or pointer coordinates.

- Document trail recovery when a USB or DisplayLink display disconnects and reconnects; manually verify cable removal, dock sleep, driver restart, resolution renegotiation, mirrored reconnect, reordered layout, primary-display handoff, and repeated cycles discard stale points and rebuild one bounded overlay from current system coordinates, tolerate temporary frame gaps without extrapolating movement, never restart display drivers, and retain no display identifiers or pointer coordinates.

- Document trail behavior in remote-desktop sessions with delayed or bursty pointer updates; manually verify steady latency, jitter, packet burst, frozen frame, reconnect, resolution change, local-to-remote handoff, and session termination keep one bounded trail aligned with system-reported coordinates, cap interpolation and discard stale samples rather than extrapolating motion, never alter remote-session settings, and retain no host names, session identifiers, application names, or pointer coordinates.

- Document trail alignment inside virtual machines with host and guest scaling; manually verify 100%, fractional, HiDPI, dynamic-resize, full-screen, seamless-mode, host-display handoff, and suspended-guest cases discard stale samples and rebuild one bounded overlay from guest system coordinates, avoid multiplying scale factors twice, tolerate delayed geometry updates without extrapolating movement, never alter VM settings, and retain no VM names, host identifiers, or pointer coordinates.

- Document trail recovery after the screen saver starts and exits; manually verify idle start, hot-corner start, password-required exit, multi-display saver, display sleep during saver, layout change while hidden, repeated cycles, and cancelled unlock clear stale points and remove overlays while content is obscured, rebuild one bounded overlay only after the session is visible, never prevent locking or simulate input, and retain no display identifiers, application names, or pointer coordinates.

- Document trail continuity when switching between a mouse, trackpad, and other pointing devices; manually verify mouse-to-trackpad, trackpad-to-mouse, Bluetooth reconnect, USB reconnect, simultaneous devices, changed acceleration, drag during handoff, and idle wake keep one bounded trail from system-reported coordinates, discard stale device samples without jumping, never alter input settings or identify hardware, and retain no device identifiers, application names, or pointer coordinates.

- Document trail behavior while presentation or focus modes change display and input conditions; manually verify presenter view, mirrored output, hidden menu bar, full-screen slides, focus enabled, notification overlays, display handoff, and exit from presentation mode keep one bounded trail from system-reported coordinates, rebuild overlays only after confirmed geometry changes, never dismiss notifications or control presentation software, and retain no display identifiers, application names, or pointer coordinates.

- Document trail rendering with Reduce Transparency and color-filter accessibility settings; manually verify transparency toggles, grayscale, color tint, increased contrast, full-screen apps, multiple displays, wake from sleep, and settings changed while running keep one legible bounded trail, rebuild overlays only after confirmed appearance changes, never alter accessibility preferences, and retain no display identifiers, application names, or pointer coordinates.

- Document behavior when trusted accessibility software programmatically repositions the pointer; manually verify short reposition, opposite-corner warp, repeated warp, drag cancellation, display-boundary jump, wake-time correction, disabled permission, and return to physical input reset the trail anchor without drawing a screen-crossing streak, resume only from system-reported coordinates, never simulate or block input, and retain no application names, accessibility-client details, or pointer coordinates.

- Document trail continuity when the system cursor changes shape; manually verify arrow, text I-beam, link hand, resize, crosshair, busy indicator, hidden cursor, and rapid shape transitions keep one bounded trail anchored to system-reported coordinates, avoid replacing or duplicating the native cursor, clear stale overlays when the cursor is intentionally hidden, never inspect underlying content to infer shape, and retain no application names or pointer coordinates.

- Document event coalescing and render-backlog handling under temporary UI load; manually verify steady movement, fast circles, rapid direction changes, drag, multi-display crossing, frame stall, wake-time burst, and recovery keep one bounded recent trail, drop superseded samples instead of replaying a long queue, preserve the newest system-reported coordinate, never delay or synthesize input, and retain no application names, timing traces, or pointer coordinates.

- Document recovery after WindowServer or graphics-session restart; manually verify clean restart, restart during movement, restart during drag, display set changed, permission retained, permission revoked, delayed coordinate source, and repeated restart remove orphaned overlays, discard stale samples, rebuild one bounded trail only after fresh system-reported coordinates arrive, never relaunch other applications or simulate input, and retain no display identifiers, application names, or pointer coordinates.

- Document trail behavior with pen tablets and stylus-derived pointer movement; manually verify hover, contact, pressure change, side-button drag, absolute positioning, display mapping change, device disconnect, and return to mouse input keep one bounded trail from system-reported pointer coordinates, reset the trail anchor on discontinuous absolute jumps, never read pressure or tablet identifiers unless required for rendering, never alter device settings, and retain no device identifiers, application names, or pointer coordinates.

- Document trail behavior when accessibility software maps a game controller to pointer movement; manually verify analog movement, digital steps, acceleration, button drag, controller disconnect, mapping disabled, display crossing, and return to mouse input keep one bounded trail from system-reported pointer coordinates, reset the trail anchor on discontinuous jumps, never read controller identifiers or raw button state unless required for rendering, never alter mappings, and retain no device identifiers, application names, or pointer coordinates.

- Document scroll-only input without false pointer movement; manually verify mouse-wheel scroll, two-finger scroll, momentum, horizontal scroll, scroll during drag, pointer stationary at display edge, app switch during momentum, and return to movement add no trail points until system-reported pointer coordinates change, preserve the existing bounded trail, never inspect scroll content or synthesize movement, and retain no application names, scroll deltas, or pointer coordinates.

- Document click-only input without false pointer movement; manually verify primary click, secondary click, double-click, click-and-hold, modifier-click, stationary drag start, accessibility-generated click, and return to movement add no trail points until system-reported pointer coordinates change, preserve the existing bounded trail, never inspect clicked content or synthesize movement, and retain no button state, application names, or pointer coordinates.

- Document trail alignment across display arrangements that use negative global coordinates; manually verify left-of-primary, above-primary, diagonal, mixed-scale, mirrored, display-disconnected, arrangement-changed, and app-relaunched cases keep one bounded trail aligned to system-reported coordinates, reset the trail anchor only when the coordinate space changes discontinuously, never normalize positions into a false primary-only space, and retain no display identifiers, application names, or pointer coordinates.

- Document trail behavior when mouse buttons are remapped by macOS or vendor software; manually verify swapped primary and secondary, middle-button remap, modifier-assisted click, drag with remapped button, profile change, mapping disabled, device reconnect, and return to defaults keep one bounded trail driven only by system-reported coordinates, never inspect button actions or alter mappings, and retain no device identifiers, button assignments, application names, or pointer coordinates.

- Document trail behavior when the macOS shake-to-locate gesture temporarily enlarges the pointer; manually verify short-shake, sustained-shake, enlarged-pointer movement, cross-display shake, full-screen app, accessibility size already enlarged, gesture disabled, and return to normal keep one bounded trail anchored to the system-reported hotspot, clear stale geometry after size transitions, never alter accessibility settings, and retain no gesture samples, application names, or pointer coordinates.

- Document trail behavior when an external eye-tracking accessibility device maps gaze to pointer movement; manually verify smooth movement, discrete jumps, dwell-click, tracking pause, recalibration, display crossing, device disconnect, and return to mouse input keep one bounded trail from system-reported pointer coordinates, reset the trail anchor on discontinuous jumps, never read gaze data or alter accessibility settings, and retain no device identifiers, application names, gaze samples, or pointer coordinates.

- Document trail behavior when the macOS Natural Scrolling preference changes during a session; manually verify mouse-wheel, two-finger-scroll, horizontal-scroll, momentum, preference-toggle, scroll-during-drag, pointer-stationary, and return-to-movement cases add no trail points unless system-reported pointer coordinates change, preserve the existing bounded trail, never alter scrolling preferences or inspect content, and retain no scroll deltas, application names, or pointer coordinates.

- Document trail behavior when Apple Pencil input through Sidecar maps to the Mac pointer; manually verify hover where supported, contact, drag, pressure change, display crossing, Sidecar disconnect, unsupported-device, and return to mouse input keep one bounded trail from system-reported pointer coordinates, reset the trail anchor on discontinuous absolute jumps, never read pressure or Pencil identifiers unless required for rendering, never alter Sidecar settings, and retain no device identifiers, application names, or pointer coordinates.

- Document trail and overlay behavior when macOS Hot Corners trigger Mission Control, Desktop, Launchpad, or screen locking; manually verify each configured action, rapid edge entry, cancelled activation, full-screen app, secondary display, corner reassignment, disabled corners, and return to movement keep one bounded aligned trail, never block edge activation or change Hot Corner settings, clear stale points across workspace transitions, and retain no corner assignments, application names, or pointer coordinates.

- Document trail behavior when macOS or a trackpad driver suppresses incidental pointer movement during typing; manually verify steady typing, modifier keys, short palm contact, intentional movement, drag-in-progress, external-mouse handoff, suppression disabled, and return to normal keep one bounded trail from system-reported coordinates, add no synthetic points for suppressed input, never inspect typed content or alter trackpad settings, and retain no keystrokes, device identifiers, application names, or pointer coordinates.

- Document trail behavior while dragging an item or window across macOS Spaces; manually verify edge-triggered Space switch, trackpad gesture during drag where supported, cancelled switch, full-screen destination, multiple-display Spaces, failed drop, drag release during transition, and return to the original Space keep one bounded aligned trail, never intercept drag ownership or workspace gestures, clear stale points after coordinate-space transitions, and retain no dragged content, Space identifiers, application names, or pointer coordinates.

- Document trail behavior during simultaneous or chorded mouse-button input; manually verify primary-plus-secondary, middle-plus-primary, side-button chord, click-hold-then-click, drag-with-second-button, remapped-buttons, device-switch, and return to ordinary movement keep one bounded trail driven only by system-reported pointer coordinates, never reinterpret or intercept application button actions, add no points without coordinate change, and retain no button states, device identifiers, application names, or pointer coordinates.

- Document trail behavior while resizing application windows from edges and corners; manually verify horizontal, vertical, diagonal, minimum-size, maximum-size, cancelled-resize, cross-display resize, full-screen transition, and return to movement keep one bounded trail anchored to system-reported pointer coordinates, never intercept resize handles or infer window content, clear stale points after geometry transitions, and retain no window titles, application names, dimensions, or pointer coordinates.

- Document trail behavior when the macOS accessibility cursor-size setting changes during a session; manually verify smaller, larger, maximum, rapid-change, movement-during-change, multi-display, full-screen, preference-reset, and return-to-default cases keep one bounded trail anchored to system-reported pointer coordinates, refresh rendering without shifting historical points, never alter accessibility settings or inspect content, and retain no preference values, application names, display identifiers, or pointer coordinates.

- Document trail behavior when a macOS display is rotated while the app is running; manually verify 90-degree, 180-degree, 270-degree, rotation-reset, movement-during-change, secondary-display-only, mirrored-display, full-screen, and return-to-default cases keep one bounded trail aligned with current system-reported coordinates, reset stale geometry-dependent points after the transition, never change display settings or inspect content, and retain no rotation values, display identifiers, application names, or pointer coordinates.

- Document trail behavior when the macOS menu bar automatically hides, reveals, or changes occupied screen space; manually verify edge reveal, timed hide, full-screen reveal, secondary-display menu bar, rapid show-hide, pointer-during-transition, setting-disabled, and return-to-movement cases keep one bounded aligned trail from current system-reported coordinates, refresh visible geometry without intercepting edge gestures, never alter menu-bar settings or inspect content, and retain no preference values, application names, display identifiers, or pointer coordinates.

- Document trail behavior when spring-loaded folders or navigation targets open during a drag; manually verify hover-to-open, nested-open, cancelled-open, delayed-open, destination-change, drag-release-during-open, feature-disabled, cross-display drag, and return-to-movement cases keep one bounded trail driven by current system-reported coordinates, never intercept drag ownership or inspect dragged content, clear stale points after coordinate-space changes, and retain no folder names, item metadata, application names, or pointer coordinates.

- Document trail rendering when the macOS accessibility pointer-outline or fill color changes during a session; manually verify default, custom-outline, custom-fill, both-custom, rapid-change, movement-during-change, multi-display, setting-reset, and return-to-default cases keep one bounded trail anchored to system-reported pointer coordinates, refresh styling without shifting historical points, never alter accessibility settings or inspect content, and retain no color values, preference values, application names, display identifiers, or pointer coordinates.

- Document trail behavior when macOS trackpad dragging modes such as three-finger drag or drag lock are enabled or changed; manually verify three-finger-drag, drag-lock, ordinary-click-drag, setting-change-mid-session, cross-display drag, cancelled-drag, device-switch, feature-disabled, and return-to-movement cases keep one bounded trail from current system-reported coordinates, never reinterpret or intercept drag ownership, add no synthetic points without coordinate change, and retain no gesture states, device identifiers, application names, or pointer coordinates.

- Document trail behavior when the macOS trackpad Tap to Click preference is enabled or changed during a session; manually verify tap, double-tap, tap-and-drag, physical-click, setting-change-mid-session, pointer-stationary, external-mouse handoff, feature-disabled, and return-to-movement cases keep one bounded trail driven only by current system-reported coordinates, never reinterpret or intercept click actions, add no synthetic points without coordinate change, and retain no click states, preference values, device identifiers, application names, or pointer coordinates.

- Document trail behavior when a wireless mouse or trackpad reports low battery or enters a power-saving state; manually verify low-battery-warning, reduced-reporting, brief-sleep, wake-on-movement, missed-sample, receiver-handoff, device-switch, charging, and return-to-normal cases keep one bounded trail driven only by current system-reported coordinates, add no interpolated jumps across stale intervals, never read device identity beyond what rendering requires or alter power settings, and retain no battery values, device identifiers, application names, or pointer coordinates.

- Document trail behavior during Magic Mouse gestures that may scroll, swipe between pages, or trigger Smart Zoom; manually verify vertical-scroll, horizontal-scroll, page-swipe, Smart-Zoom, gesture-cancelled, pointer-stationary, drag-in-progress, gesture-disabled, and return-to-movement cases add no trail points unless system-reported pointer coordinates change, preserve one bounded trail, never intercept application gestures or inspect content, and retain no gesture deltas, device identifiers, application names, or pointer coordinates.

- Document trail behavior when a remote-desktop or remote-control session connects, disconnects, or remaps pointer coordinates; manually verify local-only, remote-connect, remote-disconnect, windowed-session, full-screen-session, resolution-change, network-drop, pointer-capture-release, and return-to-local cases keep one bounded trail from current local system-reported coordinates, reset the trail anchor across discontinuous remapping, never transmit or inspect remote content, and retain no hostnames, session identifiers, application names, display identifiers, or pointer coordinates.

- Document trail behavior when the macOS primary mouse button assignment or double-click speed changes during a session; manually verify left-primary, right-primary, slow-double-click, fast-double-click, setting-change-mid-session, click-without-movement, drag-after-swap, device-switch, and return-to-default cases keep one bounded trail driven only by current system-reported coordinates, never reinterpret or intercept click actions, add no synthetic points without coordinate change, and retain no button assignments, timing values, device identifiers, application names, or pointer coordinates.

- Document trail continuity when a hardware KVM or USB switch moves the pointing device between computers; manually verify switch-away, switch-back, device-disconnect, device-reconnect, mid-drag-switch, changed-display-layout, stale-first-sample, repeated-switching, and return-to-movement cases reset the trail anchor across discontinuous handoffs, keep one bounded trail from current local system-reported coordinates, never infer or contact the other computer, and retain no hardware identifiers, hostnames, application names, display identifiers, or pointer coordinates.

- Document trail behavior during high system load, delayed rendering, or coalesced pointer events; manually verify CPU pressure, GPU pressure, short-render-stall, long-render-stall, coalesced-movement, dropped-frame, app-backgrounding, load-recovery, and return-to-normal cases keep one bounded trail based only on current system-reported samples, avoid inventing intermediate coordinates or extending fade lifetime unexpectedly, clear stale points after long gaps, never inspect other processes, and retain no process names, performance traces, application names, or pointer coordinates.

- Document trail behavior when macOS or an application hides the pointer while the user types; manually verify typing-start, sustained-typing, modifier-only, pointer-stationary, pointer-movement-restores, app-switch, full-screen, feature-not-used, and return-to-movement cases allow the visible trail to fade or clear without inventing coordinates, resume only from current system-reported pointer samples, never inspect typed content or alter cursor settings, and retain no keystrokes, application names, visibility states, or pointer coordinates.

- Document trail behavior when Universal Control moves the pointer between a Mac and another Apple device; manually verify boundary-dwell, cross-to-device, return-to-Mac, device-sleep, connection-loss, display-layout-change, drag-across-boundary, feature-disabled, and repeated-handoff cases reset the local trail anchor across discontinuous ownership changes, render only current local system-reported coordinates, never contact or inspect the other device beyond normal system input events, and retain no device identifiers, application names, display identifiers, or pointer coordinates.

- Document trail behavior when an AirPlay or other wireless display appears, changes resolution, or disconnects; manually verify connect, mirror, extend, resolution-change, latency-spike, disconnect, reconnect, pointer-during-transition, and return-to-local-only cases rebuild overlay geometry only after confirmed system changes, reset stale points across discontinuous mappings, keep one bounded trail from current local system-reported coordinates, never inspect streamed content or control the receiver, and retain no receiver names, network details, application names, display identifiers, or pointer coordinates.

- Document trail visibility when macOS accessibility color filters, grayscale, or color inversion are enabled or changed; manually verify no-filter, grayscale, red-green filter, blue-yellow filter, full-invert, classic-invert, rapid-toggle, multi-display, and return-to-default cases preserve one bounded geometrically aligned trail, use only reviewed rendering behavior without altering system settings, never inspect screen content, and retain no filter choices, display identifiers, application names, or pointer coordinates.

- Document trail behavior when macOS Hover Text or related accessibility magnification appears near the pointer; manually verify activation, modifier-held, pointer-movement, text-near-edge, multi-display, full-screen, setting-change-mid-session, feature-disabled, and return-to-movement cases keep one bounded geometrically aligned trail from current system-reported coordinates, never inspect or retain magnified text, never alter accessibility settings, and retain no content, modifier states, application names, display identifiers, or pointer coordinates.

- Document trail behavior when VoiceOver Screen Curtain is enabled or disabled; manually verify activation, deactivation, pointer-movement-while-curtained, keyboard-navigation, multi-display, screen-lock, app-switch, repeated-toggle, and return-to-normal cases clear or suspend visible trail rendering according to one reviewed rule, resume only from current system-reported coordinates without stale points, never disable Screen Curtain or inspect spoken or onscreen content, and retain no accessibility state, application names, display identifiers, or pointer coordinates.

- Document trail behavior when macOS “Displays have separate Spaces” is enabled or disabled; manually verify setting-at-launch, setting-change-mid-session, cross-display movement, full-screen Space, Mission Control, display reconnect, display reordering, repeated-toggle, and return-to-normal cases keep one bounded trail attached to current system-reported coordinates, discard stale points when coordinate spaces change, never alter Spaces settings or inspect window content, and retain no Space state, application names, display identifiers, or pointer coordinates.

- Document trail behavior when macOS display mirroring is enabled, disabled, or reconfigured; manually verify identical-resolution, mixed-resolution, scaled-mirror, mirror-enable-mid-session, mirror-disable-mid-session, primary-display-change, display reconnect, repeated-toggle, and return-to-normal cases keep one bounded trail aligned to current system-reported coordinates, discard stale points when display topology changes, never alter display settings or inspect mirrored content, and retain no mirroring state, application names, display identifiers, or pointer coordinates.

- Document trail behavior when macOS Accessibility or Input Monitoring permission is revoked, restored, or changed while the app is running; manually verify denied-at-launch, revoke-mid-session, restore-mid-session, partial-permission, screen-lock, fast-user-switch, repeated-toggle, app-relaunch, and return-to-movement cases stop global tracking safely, clear stale trail points, resume only from current system-reported coordinates after explicit authorization, never open or change system settings automatically, and retain no permission state, application names, display identifiers, or pointer coordinates.

- Document trail behavior when macOS “Shake mouse pointer to locate” temporarily enlarges the system pointer; manually verify slow-movement, rapid-shake, enlargement-start, peak-size, shrink-back, multi-display, scaled-display, setting-change-mid-session, and repeated-activation cases keep one bounded trail aligned to current system-reported coordinates without multiplying samples or treating cursor size as movement, never alter the accessibility setting or inspect screen content, and retain no pointer size, application names, display identifiers, or coordinates.

- Document trail alignment when applications or macOS change the system pointer shape and hotspot; manually verify arrow, I-beam, crosshair, pointing-hand, resize, drag, hidden-to-visible, rapid-shape-change, multi-display, and return-to-arrow cases keep one bounded trail anchored to current system-reported coordinates without inferring geometry from screen pixels, never inspect application content or override cursor shape, and retain no cursor shape, application names, display identifiers, or pointer coordinates.

- Document trail behavior across the macOS login window and fast user switching between concurrent sessions; manually verify switch-away, login-window-visible, switch-back, separate-session-launch, screen-lock, session-logout, display-reconfiguration, repeated-switch, and return-to-movement cases suspend rendering outside the owning session, clear stale points, and resume only from current system-reported coordinates, never cross session boundaries or inspect login content, and retain no account names, session identifiers, application names, display identifiers, or pointer coordinates.

- Document trail behavior when applications enter relative mouse mode or confine the pointer for games, 3D tools, or remote-control views; manually verify capture-start, captured-movement, cursor-hidden, edge-confinement, display-switch, focus-loss, capture-release, repeated-capture, and return-to-absolute-motion cases pause or bound the trail according to one reviewed rule, clear stale points on mode changes, never synthesize absolute coordinates or intercept input, and retain no application names, capture events, device identifiers, display identifiers, or pointer coordinates.

- Document trail behavior during drag-and-drop edge autoscroll in scroll views and document canvases; manually verify slow-drag, fast-drag, top-edge, bottom-edge, horizontal-edge, nested-scroll-view, display-edge, drag-cancel, drop-complete, and repeated-drag cases keep one bounded trail aligned to current system-reported coordinates, never trigger scrolling or alter drag events, clear stale points normally after release, and retain no dragged content, application names, display identifiers, event data, or pointer coordinates.

- Document trail behavior with graphics tablets and pen devices that can report hover, absolute positioning, pressure, tilt, or eraser mode; manually verify hover-entry, hover-exit, pen-contact, pressure-change-without-motion, tilt-change, eraser-switch, display-mapping-change, device-disconnect, and return-to-mouse cases keep one bounded trail based only on current system-reported pointer coordinates, never interpret or retain drawing attributes or intercept application input, and retain no device identifiers, pressure, tilt, application names, display identifiers, or pointer coordinates.

- Document trail behavior during Bluetooth or wireless pointing-device latency, burst delivery, disconnect, and reconnect; manually verify steady-link, delayed-events, burst-after-delay, brief-disconnect, long-disconnect, reconnect-at-new-position, device-switch, sleep-wake, and repeated-reconnect cases keep sampling and trail length bounded, clear stale points across discontinuities, resume only from current system-reported coordinates, never synthesize intermediate movement or alter input settings, and retain no device identifiers, timing traces, application names, display identifiers, or pointer coordinates.

- Document trail behavior when the system reports discontinuous or implausibly large pointer-coordinate jumps; manually verify display-topology-change, wake-from-sleep, device-reconnect, remote-session-return, coordinate-origin-change, single-outlier, repeated-outliers, valid-fast-cross-display-movement, and return-to-normal cases discard stale interpolation and resume from the current system-reported position according to one reviewed discontinuity rule, never clamp or rewrite application input, and retain no raw events, device identifiers, application names, display identifiers, or pointer coordinates.

- Document that scroll-wheel, trackpad-scroll, pinch, rotate, and other gesture-only input must not create trail points while the pointer remains stationary; manually verify vertical-scroll, horizontal-scroll, inertial-scroll, pinch, rotate, pressure-click, nested-scroll-view, gesture-with-small-pointer-motion, and return-to-pointer-movement cases keep trail samples tied only to current system-reported coordinate changes, never inspect gesture targets or intercept events, and retain no gesture data, application names, display identifiers, event timing, or pointer coordinates.

- Document trail behavior when macOS or device software remaps the primary, secondary, middle, or auxiliary mouse buttons; manually verify left-handed-primary, standard-primary, middle-button-drag, auxiliary-button, modifier-click, remap-mid-session, device-switch, repeated-click, and return-to-default cases keep trail geometry driven only by system-reported pointer coordinates, never interpret or alter button mappings or retain click events, and retain no button state, device identifiers, application names, display identifiers, or pointer coordinates.

- Document trail behavior when applications or macOS automatically hide the pointer after inactivity or during full-screen media; manually verify idle-hide, movement-reveal, full-screen-hide, playback-controls-reveal, app-switch, display-switch, screen-lock, repeated-hide-reveal, and return-to-normal cases clear or suspend visible trail rendering according to one reviewed rule and resume only from current system-reported coordinates, never force the pointer visible or inspect media content, and retain no visibility state, application names, media titles, display identifiers, or pointer coordinates.

- Document trail behavior when the pointer reaches, slides along, or is clipped by physical display boundaries; manually verify left-edge, right-edge, top-edge, bottom-edge, corner, unequal-display-height, gap-between-displays, mirrored-display, scaled-display, and rapid-edge-contact cases keep one bounded trail inside the current system coordinate topology without repeated stationary samples or invented cross-boundary motion, never alter pointer confinement or display arrangement, and retain no boundary state, application names, display identifiers, or pointer coordinates.

- Document trail behavior when the app resigns active status, runs in the background, or becomes active again; manually verify app-switch, Command-Tab, menu-bar-focus, full-screen-app, Mission-Control, background-idle, background-pointer-motion, reactivation-on-same-display, reactivation-on-another-display, and repeated-deactivate-reactivate cases suspend or clear rendering under one reviewed rule and resume only from the current system-reported pointer coordinate, never capture foreground application context or replay background motion, and retain no activation state, application names, display identifiers, event timing, or pointer coordinates.

- Document trail behavior when macOS, an accessibility tool, remote-control software, or an application programmatically warps the pointer; manually verify small-warp, large-warp, same-display-warp, cross-display-warp, warp-to-boundary, repeated-warp, warp-while-inactive, warp-during-drag, return-to-physical-motion, and rapid-alternation cases break or reset the trail under one reviewed discontinuity rule and resume only from current system-reported coordinates, never counteract the warp or infer its source, and retain no warp classification, application names, tool names, display identifiers, event timing, or pointer coordinates.

- Document trail geometry when system-reported pointer coordinates contain fractional values or cross displays with different backing-scale factors; manually verify integer-coordinate, fractional-coordinate, Retina-to-non-Retina, non-Retina-to-Retina, scaled-display, rotated-display, boundary-crossing, repeated-subpixel-motion, stationary-rounding, and return-to-origin cases apply one reviewed coordinate conversion without jitter, duplicated stationary points, gaps, or invented motion, never change display scaling or pointer position, and retain no scale factors, display identifiers, event timing, or pointer coordinates.

- Document trail behavior in macOS Split View and tiled-window layouts; manually verify entering-Split-View, leaving-Split-View, divider-drag, tile-left, tile-right, replace-tiled-window, full-screen-transition, display-transfer, Mission-Control-transition, and repeated-layout-change cases keep one bounded aligned trail across system coordinate changes, clear stale points under one reviewed rule, never affect window placement or intercept divider input, and retain no window titles, application names, layout state, display identifiers, event timing, or pointer coordinates.

- Document trail continuity when macOS switches graphics processors or the renderer falls back and recovers; manually verify automatic-GPU-switch, external-GPU-attach, external-GPU-detach, renderer-recreation, temporary-software-fallback, display-set-change, switch-during-motion, switch-during-drag, repeated-switch, and recovery cases remove orphaned overlays, discard stale render state, and resume one bounded trail only from current system-reported coordinates, never force a graphics mode or alter pointer input, and retain no processor names, application names, display identifiers, event timing, or pointer coordinates.

- Document trail contrast and resource refresh when the desktop picture or dynamic wallpaper changes; manually verify static-light-wallpaper, static-dark-wallpaper, scheduled-dynamic-change, appearance-linked-change, per-Space-wallpaper, per-display-wallpaper, rapid-change, change-during-motion, change-during-drag, and restored-wallpaper cases preserve one bounded aligned trail with readable reviewed styling and no stale frames, never inspect or classify wallpaper content or modify desktop settings, and retain no image data, wallpaper names, Space identifiers, display identifiers, event timing, or pointer coordinates.

- Document behavior when launched in macOS Safe Mode or another reduced-graphics boot environment; manually verify supported-launch, unsupported-launch, missing-acceleration, limited-display-services, permission-unavailable, one-display, external-display, movement-after-launch, clean-quit, and normal-boot-return cases either render one bounded aligned trail or fail visibly under one reviewed support rule, remove any partial overlays, never change boot or security settings or simulate input, and retain no boot-state history, hardware names, application names, display identifiers, event timing, or pointer coordinates.

- Document support boundaries for standard, managed, guest, and restricted macOS user accounts; manually verify standard-account, managed-account, guest-account, permission-preapproved, permission-blocked-by-policy, settings-write-denied, login-item-denied, one-display, multiple-displays, clean-quit, and return-to-standard-account cases either render one bounded aligned trail or fail visibly under one reviewed rule, never bypass configuration profiles, parental controls, permissions, or account restrictions, and retain no account names, policy contents, application names, display identifiers, event timing, or pointer coordinates.

- Document menu-bar control continuity when the active menu bar or primary display moves between screens; manually verify primary-display-change, click-to-activate-other-display, menu-bar-auto-hide, external-display-connect, external-display-disconnect, mirrored-mode, extended-mode, full-screen-app, rapid-handoff, and return-to-original-primary cases keep exactly one reachable control and one bounded aligned trail, remove stale menu-bar items and overlays under one reviewed rule, never change display arrangement or focus, and retain no menu-bar state, application names, display identifiers, event timing, or pointer coordinates.

- Document menu-bar controls and trail rendering after macOS language, locale, or right-to-left layout changes; manually verify left-to-right-locale, right-to-left-locale, language-change-while-running, locale-change-after-relaunch, longer-menu-labels, mirrored-menu-layout, multiple-displays, full-screen-app, rapid-switch, and return-to-original-locale cases keep controls reachable and one bounded aligned trail without stale overlays or clipped labels, never alter system language or infer user identity from locale, and retain no locale history, account names, application names, display identifiers, event timing, or pointer coordinates.

- Document restoration of preferences through Time Machine, Migration Assistant, or a copied user profile; manually verify current-settings-restore, older-schema-restore, future-schema-restore, partial-preferences, corrupted-preferences, missing-permissions, changed-display-set, restored-login-item, first-launch-after-restore, and clean-reset cases migrate only supported settings, rebuild one bounded trail from fresh system-reported coordinates, remove duplicate overlays and controls, never restore transient pointer samples or bypass current permissions, and retain no backup paths, account names, application names, display identifiers, event timing, or pointer coordinates.

- Document menu-bar control layout and trail rendering when macOS system text size, display zoom, or UI scaling changes; manually verify default-text, larger-text, smaller-text, scaled-resolution, longer-menu-labels, clipped-label-risk, multiple-displays, full-screen-app, change-while-running, and restored-setting cases keep controls reachable and one bounded aligned trail without stale overlays, truncated essential actions, or invented pointer motion, never modify accessibility or display settings automatically, and retain no text-size history, account names, application names, display identifiers, event timing, or pointer coordinates.

- Document VoiceOver accessibility for menu-bar controls without coupling spoken focus to trail sampling; manually verify control-names, control-values, toggle-actions, focus-order, keyboard-activation, pointer-movement-during-speech, multiple-displays, full-screen-app, VoiceOver-restart, and restored-setting cases expose stable concise labels and one reachable control set while the trail follows only current system-reported pointer coordinates, never inspect spoken content or synthesize pointer motion from accessibility focus, and retain no spoken text, focus history, application names, display identifiers, event timing, or pointer coordinates.

- Document menu-bar icon and trail styling when macOS accent color, highlight color, or appearance tint changes; manually verify default-accent, graphite-accent, colored-accent, highlight-change, light-appearance, dark-appearance, change-while-running, multiple-displays, high-contrast-mode, and restored-setting cases keep one recognizable reachable control and one bounded aligned trail with reviewed contrast, never infer user identity from appearance choices or modify system styling automatically, and retain no color-choice history, account names, application names, display identifiers, event timing, or pointer coordinates.

- Document non-flashing trail and menu-bar behavior under macOS Dim Flashing Lights or equivalent motion-safety settings; manually verify setting-off, setting-on, rapid-toggle, high-velocity-motion, dense-trail, color-change, appearance-change, multiple-displays, full-screen-app, and restored-setting cases keep one bounded aligned trail without intentional flashes, rapid luminance pulses, or stale overlay bursts, never claim system-level flash detection or modify accessibility settings automatically, and retain no accessibility-setting history, application names, display identifiers, event timing, or pointer coordinates.

- Document menu-bar control behavior when available menu-bar space is crowded or managed by a menu-bar organizer; manually verify many-system-items, narrow-display, notch-display, hidden-item, organizer-collapse, organizer-expand, multiple-displays, full-screen-app, appearance-change, and restored-layout cases keep exactly one reachable control or fail visibly under one reviewed rule while preserving one bounded aligned trail, never manipulate unrelated menu items or infer installed applications from layout, and retain no menu-bar inventory, organizer names, application names, display identifiers, event timing, or pointer coordinates.

- Document first-launch behavior under macOS Gatekeeper quarantine and App Translocation; manually verify signed-and-notarized, quarantined-download, translocated-launch, moved-after-first-launch, unsigned-build, signature-invalid, permission-prompt, login-item-request, clean-quit, and normal-relaunch cases either render one bounded aligned trail from a stable supported location or fail visibly under one reviewed rule, remove partial overlays and duplicate controls, never clear quarantine attributes, bypass Gatekeeper, rewrite the app bundle, or infer download origin, and retain no paths, signing details, application names, display identifiers, event timing, or pointer coordinates.

- Document support boundaries under macOS Lockdown Mode or equivalent hardened system restrictions; manually verify mode-off, mode-on-before-launch, mode-enabled-while-running, permission-available, permission-blocked, login-item-blocked, one-display, multiple-displays, clean-quit, and normal-mode-return cases either render one bounded aligned trail using permitted system APIs or fail visibly under one reviewed rule, remove partial overlays and duplicate controls, never weaken security settings, bypass restrictions, simulate input, or infer why the mode is enabled, and retain no security-setting history, account names, application names, display identifiers, event timing, or pointer coordinates.

- Document compatibility checks after macOS Rapid Security Responses, minor system updates, or privacy-database migrations; manually verify update-before-launch, update-while-running, permission-preserved, permission-reprompted, permission-denied, login-item-preserved, display-services-restarted, one-display, multiple-displays, clean-quit, and rollback-to-supported-build cases either restore one bounded aligned trail through permitted APIs or fail visibly under one reviewed rule, remove stale overlays and duplicate controls, never alter system update state, reset privacy databases, bypass permissions, or simulate input, and retain no update history, account names, application names, display identifiers, event timing, or pointer coordinates.

- Document privacy-permission behavior after the app bundle is replaced, re-signed, moved, or restored from backup; manually verify unchanged-signed-update, signature-change, bundle-identifier-change, moved-bundle, restored-older-build, permission-preserved, permission-reprompted, permission-denied, one-display, multiple-displays, and clean-quit cases either render one bounded aligned trail through currently authorized APIs or fail visibly under one reviewed rule, remove partial overlays and duplicate controls, never reset the privacy database, copy consent between identities, bypass prompts, or simulate input, and retain no paths, signing details, permission history, application names, display identifiers, event timing, or pointer coordinates.

- Document trail behavior in remote-desktop, screen-control, and virtual-display sessions; manually verify local-session, remote-view-only, remote-control, session-connect, session-disconnect, virtual-display-added, coordinate-remapping, permission-unavailable, one-display, multiple-displays, and clean-quit cases either render one bounded aligned trail from the current system-reported pointer on an explicitly supported session or fail visibly under one reviewed rule, remove stale overlays and duplicate controls, never capture remote content, infer the remote party, inject input, or persist session metadata, and retain no hostnames, account names, application names, display identifiers, event timing, or pointer coordinates.

- Document cleanup and recovery after unexpected app termination, WindowServer restart, or graphical-session reset; manually verify normal-quit, forced-termination, process-crash, WindowServer-restart, display-services-reset, relaunch-before-cleanup, login-item-relaunch, one-display, multiple-displays, and repeated-restart cases restore at most one reachable control and one bounded aligned trail from fresh system-reported coordinates, remove or let the system discard stale overlays under one reviewed rule, never reuse transient pointer samples, alter crash reports, inject input, or persist session metadata, and retain no crash contents, account names, application names, display identifiers, event timing, or pointer coordinates.

- Document bounded trail behavior under memory pressure or graphics-resource exhaustion; manually verify normal-memory, gradual-pressure, sudden-pressure, allocation-failure, graphics-resource-reset, dense-trail, multiple-displays, pressure-recovery, settings-change-during-pressure, and clean-quit cases reduce or suspend optional rendering under one reviewed rule while keeping at most one reachable control and one bounded aligned trail, remove owned buffers and stale overlays safely, never terminate unrelated processes, increase system limits, synthesize pointer samples, or persist pressure telemetry, and retain no process names, memory contents, application names, display identifiers, event timing, or pointer coordinates.

- Document frame pacing and adaptive trail sampling under sustained CPU or graphics load; manually verify idle-load, steady-medium-load, short-spike, sustained-high-load, dropped-frame, delayed-callback, dense-trail, one-display, multiple-displays, load-recovery, and clean-quit cases reduce optional sample density or visual complexity under one reviewed bound while keeping one aligned trail based only on current system-reported pointer coordinates, never invent intermediate motion, raise process priority aggressively, starve foreground apps, or persist performance telemetry, and retain no process names, application names, display identifiers, frame timings, event timing, or pointer coordinates.

- Document trail alignment and frame pacing across mixed refresh-rate displays, including ProMotion and fixed-refresh external screens; manually verify fixed-60-Hz, fixed-high-refresh, adaptive-refresh, mixed-refresh-displays, pointer-crossing-displays, refresh-change-while-running, mirroring, display-connect, display-disconnect, full-screen-app, and clean-quit cases keep one bounded aligned trail driven by current system-reported coordinates without speed changes tied to frame rate, stale overlays, or duplicate controls, never force a display mode, infer unsupported timing, or persist refresh telemetry, and retain no hardware names, application names, display identifiers, frame timings, event timing, or pointer coordinates.

- Document trail appearance and alignment when the pointer crosses between HDR, SDR, wide-color, and standard-color displays; manually verify SDR-only, HDR-enabled, HDR-disabled-while-running, wide-color-display, standard-color-display, mixed-color-spaces, pointer-crossing-displays, mirroring, display-connect, display-disconnect, full-screen-video, and clean-quit cases keep one bounded aligned trail with reviewed contrast and no stale overlays or duplicate controls, never force HDR, alter color profiles, sample screen content, or infer display calibration, and retain no hardware names, color-profile names, application names, display identifiers, frame timings, event timing, or pointer coordinates.

- Document coordinate mapping and trail alignment on rotated portrait, upside-down, and mixed-orientation displays; manually verify landscape, portrait-left, portrait-right, upside-down, rotation-while-running, mixed-orientation-displays, pointer-crossing-displays, mirroring, display-connect, display-disconnect, full-screen-app, and clean-quit cases rebuild one bounded aligned trail from current system-reported display transforms without stale overlays, mirrored axes, or duplicate controls, never change display rotation, infer transforms from cached geometry, or persist orientation history, and retain no hardware names, application names, display identifiers, event timing, or pointer coordinates.

- Document coordinate mapping for AirPlay, virtual, and dynamically scaled displays; manually verify AirPlay-connect, AirPlay-disconnect, virtual-display-created, virtual-display-removed, resolution-change, scaling-change, pointer-crossing-displays, mirroring, one-physical-plus-virtual-display, multiple-virtual-displays, full-screen-app, and clean-quit cases rebuild one bounded aligned trail from current system-reported display geometry without stale overlays, coordinate jumps, or duplicate controls, never force streaming or scaling settings, infer geometry from cached modes, capture display content, or persist session metadata, and retain no device names, application names, display identifiers, event timing, or pointer coordinates.

- Document trail contrast and stability during automatic or user-initiated display-brightness changes; manually verify fixed-brightness, gradual-change, abrupt-change, ambient-light-adjustment, brightness-change-while-moving, dimmed-display, wake-transition, mixed-brightness-displays, pointer-crossing-displays, full-screen-app, and clean-quit cases keep one bounded aligned trail with reviewed contrast and no stale overlays or duplicate controls, never change brightness, read ambient-sensor history, sample screen content, infer room conditions, or persist display telemetry, and retain no hardware names, application names, display identifiers, brightness values, event timing, or pointer coordinates.

- Document trail appearance and alignment while macOS display Reference Modes or color presets change; manually verify default-mode, reference-mode-enabled, reference-mode-disabled-while-running, preset-switch, mixed-mode-displays, pointer-crossing-displays, mirroring, display-connect, display-disconnect, full-screen-app, and clean-quit cases keep one bounded aligned trail with reviewed contrast and no stale overlays or duplicate controls, never change the selected mode, infer calibration data, sample screen content, or persist color-management telemetry, and retain no hardware names, preset names, application names, display identifiers, event timing, or pointer coordinates.

- Document trail cleanup and alignment during Mission Control and desktop-space overview transitions; manually verify enter-Mission-Control, exit-Mission-Control, rapid-toggle, pointer-moving-during-transition, create-space, remove-space, reorder-space, pointer-crossing-displays, separate-spaces-per-display, full-screen-space, and clean-quit cases keep at most one bounded aligned trail from current system-reported coordinates and remove transient stale overlays under one reviewed rule, never enumerate window contents, infer workspace activity, inject input, or persist space-transition telemetry, and retain no application names, window titles, space identifiers, display identifiers, event timing, or pointer coordinates.

- Document trail cleanup and alignment during App Exposé and per-application window overview transitions; manually verify enter-App-Exposé, exit-App-Exposé, rapid-toggle, pointer-moving-during-transition, app-with-one-window, app-with-many-windows, app-with-no-visible-windows, pointer-crossing-displays, full-screen-space, application-quit-during-overview, and clean-quit cases keep at most one bounded aligned trail from current system-reported coordinates and remove transient stale overlays under one reviewed rule, never enumerate window contents, infer document activity, inject input, or persist overview telemetry, and retain no application names, window titles, space identifiers, display identifiers, event timing, or pointer coordinates.

- Document trail behavior while desktop widgets enter interaction or edit mode; manually verify static-widget, widget-hover, widget-click, widget-edit-mode, add-widget, remove-widget, rearrange-widget, pointer-moving-between-widgets, multiple-displays, desktop-reveal, application-activation, and clean-quit cases keep one bounded aligned trail from current system-reported coordinates without stale overlays or duplicate controls, never intercept widget input, inspect widget content, infer user activity, reorder widgets, or persist interaction telemetry, and retain no widget names, application names, display identifiers, event timing, or pointer coordinates.

- Document trail behavior while Spotlight search opens, updates, moves, or closes; manually verify open-Spotlight, close-Spotlight, keyboard-open, menu-bar-open, query-updated, results-changing, Spotlight-moved, pointer-crossing-displays, full-screen-app, display-connect, display-disconnect, and clean-quit cases keep one bounded aligned trail from current system-reported coordinates without stale overlays or duplicate controls, never inspect search queries or results, intercept keyboard or pointer input, infer user intent, move Spotlight, or persist interaction telemetry, and retain no queries, result titles, application names, display identifiers, event timing, or pointer coordinates.

- Document trail behavior while Siri opens, updates, moves, or closes its system overlay; manually verify keyboard-open, menu-bar-open, voice-activation, Siri-listening, Siri-responding, overlay-moved, rapid-open-close, pointer-crossing-displays, full-screen-app, display-connect, display-disconnect, and clean-quit cases keep one bounded aligned trail from current system-reported coordinates without stale overlays or duplicate controls, never inspect requests or responses, capture audio, intercept keyboard or pointer input, infer user intent, move Siri, or persist interaction telemetry, and retain no request text, response text, audio, application names, display identifiers, event timing, or pointer coordinates.

- Document trail behavior while macOS Dictation opens, listens, inserts text, or closes its system overlay; manually verify keyboard-start, menu-start, dictation-listening, dictation-paused, text-insertion, microphone-unavailable, permission-denied, rapid-start-stop, pointer-crossing-displays, full-screen-app, application-switch, and clean-quit cases keep one bounded aligned trail from current system-reported coordinates without stale overlays or duplicate controls, never capture audio or dictated text, inspect target fields, intercept keyboard or pointer input, infer user intent, or persist interaction telemetry, and retain no audio, dictated text, application names, field contents, display identifiers, event timing, or pointer coordinates.

- Document trail behavior while Emoji & Symbols or Character Viewer opens, searches, inserts a character, or closes; manually verify keyboard-open, menu-open, compact-viewer, full-viewer, search-active, category-change, character-inserted, viewer-moved, rapid-open-close, pointer-crossing-displays, full-screen-app, and clean-quit cases keep one bounded aligned trail from current system-reported coordinates without stale overlays or duplicate controls, never inspect searches or selected characters, intercept keyboard or pointer input, infer user intent, move the viewer, or persist interaction telemetry, and retain no search text, selected characters, application names, field contents, display identifiers, event timing, or pointer coordinates.

- Document trail behavior while the macOS Input Source menu opens, changes keyboard layout, or closes; manually verify menu-bar-open, keyboard-shortcut-open, layout-selected, layout-unchanged, rapid-layout-switch, input-source-added, input-source-removed, menu-moved, pointer-crossing-displays, full-screen-app, application-switch, and clean-quit cases keep one bounded aligned trail from current system-reported coordinates without stale overlays or duplicate controls, never inspect typed text, intercept keyboard or pointer input, change input sources, infer language use, or persist interaction telemetry, and retain no layout names, typed text, application names, display identifiers, event timing, or pointer coordinates.

- Document trail behavior while Keyboard Viewer or Accessibility Keyboard opens, changes layout, receives focus, or closes; manually verify menu-open, shortcut-open, layout-change, accessibility-keyboard-open, accessibility-keyboard-close, focus-change, pointer-over-keyboard, rapid-open-close, pointer-crossing-displays, full-screen-app, application-switch, and clean-quit cases keep one bounded aligned trail from current system-reported coordinates without stale overlays or duplicate controls, never inspect typed text, infer selected keys, intercept keyboard or pointer input, change layouts, or persist interaction telemetry, and retain no layout names, typed text, key selections, application names, display identifiers, event timing, or pointer coordinates.

### Modifier and Caps Lock indicators

Verify that temporary system indicators for Caps Lock and modifier keys do not displace or obscure the pointer trail. The overlay should remain visually aligned across input sources without intercepting keystrokes, retaining key-state history, or exposing typed content.

### Keyboard accessibility features

Verify pointer-trail behavior while Sticky Keys, Slow Keys, or Bounce Keys are enabled and while their temporary system overlays appear. The trail must remain aligned and responsive without reading keyboard events, changing accessibility settings, retaining key-state history, or exposing typed content.

### Alternate pointer control

Verify the trail with Dwell Control, head pointer, and other system-provided alternate pointer actions. Render from the final system pointer position without interpreting gestures or dwell selections, changing accessibility settings, duplicating clicks, persisting movement history, or exposing the active application.

### Auto-hidden menu bar boundaries

Verify pointer-trail alignment when the macOS menu bar automatically hides and reappears, including near display corners and camera cutout areas. The trail should follow system-reported coordinates without forcing system UI open, drawing stale segments over the menu bar, changing display settings, or recording pointer history.

### Enlarged and recolored pointer

Verify trail alignment when macOS pointer size, outline color, or fill color differs from the defaults and when shake-to-locate temporarily enlarges the pointer. The trail should remain visually distinct without resetting accessibility choices, sampling screen content, persisting pointer appearance, or generating duplicate segments.

### Visibility without color cues

Verify the pointer trail with grayscale, inverted colors, color filters, and increased-contrast settings. Shape, spacing, and timing should keep the trail understandable without relying on hue alone, while the app must not inspect screen content, override accessibility choices, persist filter state, or reveal pointer history.

### Reduced-motion behavior

Respect macOS Reduce Motion and related motion-sensitivity settings by offering a low-motion trail that remains useful without rapid scaling, flashing, or long animated decay. Do not change the system preference, infer a health condition, persist accessibility state, or let the fallback obscure the pointer or active controls.

### Fast user switching and lock state

Stop rendering and discard transient trail state when the session locks, logs out, or switches to another macOS user, then resume only in the active authorized session. Do not draw over the login window, share preferences across users unexpectedly, retain pointer coordinates, or expose the previous user's application context.

### Display sleep and wake transitions

Clear transient trail segments when a display sleeps, disconnects, or changes power state, and resume from the first valid system pointer position after wake. Do not replay stale coordinates, flash overlays on the lock screen, alter display sleep settings, or persist timing and display identifiers.

### Screen sharing and recording

Define whether the pointer trail appears in screenshots, screen recordings, and screen-sharing sessions, with a clear user-controlled privacy setting. The app must not capture screen content itself, reveal excluded application context, retain recording state, or silently change behavior when a sharing session starts or ends.

### Mirrored-display transitions

Verify trail alignment when displays enter or leave mirroring, AirPlay, Sidecar, or another virtual-display mode. Rebuild coordinate mappings from current system geometry, avoid duplicate trails on mirrored surfaces, and never persist display identifiers, force a display mode, or replay coordinates from the previous arrangement.

## Verification note — remote-desktop sessions

Verify trail behavior when a remote-desktop or virtual-session client connects, changes scaling, captures the pointer, releases it, or disconnects. Reset coordinate mappings at each boundary, draw only from the current local system pointer state, avoid replaying remote or stale coordinates, and never persist remote host names, session identifiers, window titles, or pointer history.

## Verification note — cursor-warp discontinuities

When another authorized application or system feature warps the pointer to a new coordinate, treat the jump as a discontinuity rather than drawing a trail across the intervening screen. Resume from the next confirmed local pointer sample, preserve current display mapping, never counteract or repeat the warp, and retain no source-application identity, target coordinate, or pre-warp history.

## Verification note — alternate primary mouse button

Verify that menu-bar controls and any pointer-triggered actions respect the operating system's configured primary mouse button, including left-handed and device-specific settings. Do not reinterpret secondary clicks, synthesize button events, alter the user's preference, or let a button change shift trail coordinates; retain no click history, device identifier, or application identity.

## Verification note — external-mouse reconnection

Verify trail continuity when a USB or wireless mouse disconnects, reconnects, changes receiver, or hands control back to the built-in trackpad. Reset the trail anchor at discontinuous jumps, use only current system pointer coordinates, avoid synthetic movement or stale samples, and retain no device name, hardware address, receiver identifier, battery state, or prior pointer history.

## Verification note — Force Touch and pressure clicks

Verify that Force Touch, pressure-sensitive clicks, and haptic feedback do not alter trail coordinates, density, color, or menu-bar control state unless an explicitly documented action requires a normal primary click. Do not read or retain pressure values, synthesize haptics, reinterpret secondary force stages, or change trackpad settings; retain no click history or device identity.

## Verification note — global shortcut conflicts

If a global shortcut is offered for trail controls, verify registration against existing system and application shortcuts and fail visibly when the combination is unavailable. Do not intercept ordinary typing, secure input, modifier-only presses, or reserved accessibility commands, and never rewrite another app's shortcut; retain no keystroke history, focused-window title, application identity, or rejected key sequence.

## Verification note — runtime permission revocation

Verify behavior when a required system permission is revoked while CursorTrail is running. Stop only the affected capture or control path, clear transient trail state, show a bounded actionable status, and resume only after the operating system confirms restored authorization; never repeatedly prompt, bypass privacy controls, retain pointer history, or log user, application, window, or permission-database identifiers.

## Verification note — Accessibility permission scope

Request macOS Accessibility permission only for a documented feature that cannot use a narrower public API, and keep basic settings and explanatory screens usable when permission is absent. Verify denial, later approval, and revocation without repeated prompts or silent degradation; never use authorization to inspect unrelated UI, synthesize input, retain pointer history, or log user, application, window, or accessibility-database identifiers.

## Verification note — Screen Recording permission scope

Do not request macOS Screen Recording permission for cursor-trail rendering unless a separately documented feature truly requires captured screen content. Keep normal trail controls usable without it, explain the exact purpose before any system prompt, and handle denial or revocation without repeated prompts; never capture unrelated pixels, window titles, application identity, pointer history, or permission-database identifiers.

## Verification note — Input Monitoring permission scope

Do not request macOS Input Monitoring permission unless a documented feature cannot use a narrower pointer API. Keep trail settings and explanatory screens usable when permission is absent, explain the exact purpose before the system prompt, and handle denial or revocation without repeated prompts; never capture keyboard content, unrelated button events, application identity, window titles, device identifiers, or historical pointer data.

## Verification note — Automation permission scope

Do not request macOS Automation permission unless a documented integration must control a specifically named application and cannot use a narrower public handoff. Keep trail rendering and settings usable without it, explain the exact target and action before the system prompt, and handle denial or revocation cleanly; never enumerate unrelated apps, inspect documents, synthesize input, retain pointer history, or log user, window, application, or permission-database identifiers.

## Verification note — Location permission exclusion

Verify that CursorTrail never requests macOS Location Services permission for trail rendering, display mapping, updates, or settings. Any future location-dependent feature must remain separately opt-in with a documented need and narrower alternative review; current functionality must work when location access is denied or disabled, and no coordinates, network-derived location, application identity, window title, or pointer history may be collected or logged.

## Bluetooth permission boundary

CursorTrail's core pointer visualization must not request Bluetooth access or initialize Bluetooth discovery. If a future external-device feature needs Bluetooth, place it behind a separate explicit opt-in, explain the device data used, and stop scanning immediately when the feature is disabled. Denying or revoking permission must not affect trails for the system pointer.

## Contacts permission boundary

CursorTrail's core visualization must not request Contacts access or read the system address book. If a future sharing feature needs recipient selection, use a system-provided picker where possible, make access explicit and optional, and avoid retaining unrelated contact fields. Denying or revoking permission must not affect pointer trails, presets, or local settings.

## Calendar permission boundary

CursorTrail's core visualization must not request Calendar or Reminders access or initialize EventKit stores. If a future scheduling feature needs calendar integration, make it separately opt-in, request the narrowest available scope, and avoid reading unrelated event titles, attendees, or locations. Denying or revoking access must not affect trails, presets, updates, or local settings.

## File-access permission boundary

CursorTrail's core visualization must not request Full Disk Access or broad Files and Folders permissions. Import and export should use user-selected files through system pickers, retain access only as long as needed for that action, and avoid scanning unrelated directories or metadata. Denying or revoking file access must not affect trails, built-in presets, updates, or local settings.

## Camera permission boundary

CursorTrail's core visualization must not request Camera access or initialize capture devices. If a future presentation feature needs live video, make it separately opt-in, show a clear active-capture indicator, and avoid retaining frames or device metadata unless the user explicitly exports them. Denying or revoking permission must not affect trails, presets, updates, or local settings.

## Microphone permission boundary

CursorTrail's core visualization must not request Microphone access or initialize audio capture sessions. If a future presentation feature responds to sound, make it separately opt-in, process levels locally where possible, display a clear active-capture indicator, and avoid retaining audio. Denying or revoking permission must not affect trails, presets, updates, or local settings.

## Speech Recognition permission boundary

CursorTrail's core visualization must not request Speech Recognition access or initialize speech recognizers. If a future presentation feature accepts voice commands, make it separately opt-in, explain whether audio leaves the device, show a clear listening indicator, and avoid retaining transcripts. Denying or revoking permission must not affect trails, presets, updates, or local settings.

## Photos permission boundary

CursorTrail's core visualization must not request broad Photos library access. If a future preset or background feature imports an image, use the system picker or limited-library access, process only the selected item, and avoid reading unrelated metadata or albums. Denying or revoking permission must not affect trails, built-in presets, updates, or local settings.

## Media-library permission boundary

CursorTrail's core visualization must not request Media Library or Apple Music access. If a future audio-reactive feature offers track selection, use a user-initiated system picker where possible, read only the selected item's minimal metadata, and avoid scanning listening history or playlists. Denying or revoking access must not affect trails, presets, updates, or local settings.

## USB device-access boundary

CursorTrail's core visualization must not enumerate USB devices, request broad USB entitlements, or read raw HID reports. If a future accessory feature supports a specific device class, make it separately opt-in, validate vendor and product scope, and stop access when disabled or disconnected. Refusing device access must not affect system-pointer trails, presets, updates, or local settings.

## Local Network permission boundary

CursorTrail's core visualization must not request Local Network access, browse Bonjour services, or scan private address ranges. Updates and license checks should use ordinary outbound HTTPS without discovering nearby devices. If a future companion-device feature needs LAN communication, make it separately opt-in, explain the endpoints used, and ensure denial does not affect trails, presets, or local settings.

## Developer Tools permission boundary

CursorTrail's core visualization must not request Developer Tools privacy access, attach a debugger, alter code-signing policy, or launch developer utilities on the user's behalf. Updates and diagnostics should run through ordinary signed application flows with least privilege. If a future diagnostic integration needs developer tooling, make it separately opt-in, scope it to an explicit session, and ensure denial does not affect trails, presets, or local settings.

## App Management permission boundary

CursorTrail's core visualization must not request App Management privacy access, modify other applications, or update software outside its own signed installation. Self-update workflows should verify signatures, constrain writes to the approved application location, and provide a clear user confirmation when required. Any future integration that manages another app must be separately opt-in and denial must not affect trails, presets, or local settings.

## Multicast networking boundary

CursorTrail's core visualization must not require multicast networking, discover nearby hosts, or advertise services on the local network. Updates and license checks should use ordinary outbound HTTPS without multicast entitlements. If a future companion-device feature needs multicast discovery, make it separately opt-in, constrain service types and retention, explain the traffic clearly, and ensure denial does not affect trails, presets, or local settings.

## System Extension boundary

CursorTrail's core visualization must not install or activate a System Extension, modify network or endpoint security policy, or require administrator approval. Updates and diagnostics should remain inside the signed application and its documented support directories. If a future feature genuinely needs an extension, ship it as a separately reviewed opt-in component with clear removal steps, and ensure denial does not affect trails, presets, or local settings.

## DriverKit boundary

CursorTrail's core visualization must not install DriverKit extensions, communicate with custom hardware drivers, or require elevated approval for device access. Standard pointer events and documented application APIs should cover normal operation. If a future accessory feature needs DriverKit, ship it as a separately reviewed opt-in component with clear removal steps, minimal device scope, and no effect on trails, presets, or local settings when declined.

## Matter accessory boundary

CursorTrail's core visualization must not discover, commission, or control Matter accessories, request household fabrics, or retain smart-home topology. Any future companion-lighting integration should be separately opt-in, limited to user-selected devices, use minimal local state, and provide a clear disconnect path. Denial or removal of accessory access must not affect trails, presets, updates, or local settings.

## App Intents boundary

CursorTrail's core visualization must remain fully usable without App Intents, Shortcuts, or voice-trigger integrations. Any future intent should expose only narrow user-invoked actions such as selecting a preset, avoid returning local settings in system surfaces, and confirm changes that affect startup behavior. Removing donated shortcuts or disabling the integration must not alter trails, presets, updates, or stored preferences.

## Wallet boundary

CursorTrail's core visualization must not request Wallet access, enumerate passes, or create payment-related passes. Licensing and receipts should use the platform's ordinary purchase records without exposing pass data. If a future promotional pass is offered, make it separately opt-in with minimal public metadata, and ensure denial or removal does not affect trails, presets, updates, or local settings.

## CarPlay boundary

CursorTrail's core visualization must not require CarPlay access, present cursor effects on vehicle displays, or expose local presets through driving interfaces. Any future in-car integration should be separately reviewed, audio-first, limited to non-distracting status controls, and disabled while detailed interaction is unsafe. Lack or denial of CarPlay access must not affect trails, presets, updates, or local settings.

## Managed Settings boundary

CursorTrail's core visualization must not request Family Controls or Managed Settings authorization, shield other applications, or enforce device-usage restrictions. Presets and startup behavior should remain ordinary user preferences. Any future focus integration must be separately opt-in, avoid exposing application-usage data, and ensure denial or removal does not affect trails, updates, or local settings.

## Background Assets boundary

CursorTrail's core visualization must not depend on privileged Background Assets downloads or silently fetch large effect packs. Optional presets should be user-initiated, integrity-checked, size-bounded, removable, and safe to postpone on constrained networks or storage. Disabling background downloads must not affect built-in trails, updates, licensing, or local settings.

## External Accessory boundary

CursorTrail's core visualization must not require External Accessory sessions, enumerate connected proprietary devices, or retain accessory identifiers. Standard pointer and application APIs should cover normal operation. If a future lighting accessory integration is added, make it separately opt-in, restrict communication to a user-selected device, and ensure disconnecting or declining access does not affect trails, presets, updates, or local settings.

## Game Controller boundary

CursorTrail's core visualization must not require game-controller discovery, capture background controller input, or store device identifiers. Any future controller shortcut should be separately opt-in, foreground-only, remappable, and equivalent to an ordinary keyboard or pointer action. Disconnecting or declining a controller must not affect trails, presets, updates, or local settings.

## Background Tasks boundary

CursorTrail should not require indefinite background execution after the user quits the app. Any future update check or maintenance task must be bounded, user-visible in settings, free of hidden persistence, and cancelled promptly on termination or feature disablement. Core trail rendering must remain local to the active session, and routine diagnostics should not include cursor coordinates, application names, or document context.

## ScreenCaptureKit exclusion

CursorTrail must not use ScreenCaptureKit or request screen-recording permission for core trail rendering. The effect should derive only from live pointer coordinates needed for the visible session, without capturing displays, windows, application identity, document content, or audio. A future recording feature would require a separate explicit opt-in, clear recording indicator, bounded output destination, immediate stop control, and full functionality when permission is denied or revoked.

## HID-device access boundary

CursorTrail must not enumerate or open raw HID devices for core trail rendering when standard pointer events provide the required coordinates. Do not collect device serial numbers, vendor or product identifiers, button reports, keyboard data, or historical input streams, and keep the app usable without Input Monitoring permission. Any future device-specific integration must be a separate explicit opt-in with a named purpose, bounded session, revocation path, and no background discovery.

## Metal frame-capture exclusion

Production builds of CursorTrail should not enable Metal or GPU frame capture during ordinary trail rendering. Keep developer capture tools behind an explicit debug workflow, exclude pointer coordinates, application identity, window content, and user settings from exported traces, and remove temporary captures after review. Trail rendering and diagnostics must remain usable without screen-recording permission, developer tooling, or persistent GPU captures.

## Energy-impact diagnostics

Measure CursorTrail energy impact with aggregate frame rate, wakeup, CPU, and GPU counters rather than recording pointer paths or application context. Run diagnostics for a bounded session, label hardware and power-mode assumptions without device identifiers, and remove temporary traces after review. Optimization decisions should preserve visible trail behavior and menu responsiveness without collecting cursor coordinates, window titles, document content, or user identity.

## Display-scale transition check

Verify that moving the cursor and overlay between displays with different backing scales preserves trail size, point spacing, fade timing, and alignment without duplicating render surfaces. Recompute scale-dependent geometry only after the destination display is confirmed, clear stale transient points at the boundary, and keep settings deterministic across display reconnects. Diagnostics should use synthetic coordinates and must not retain pointer paths, display identifiers, window titles, or application context.

## Display color-space transition

Verify that moving the trail overlay between displays with different color spaces preserves the selected color, opacity, blend behavior, and fade without clipping or unexpected saturation. Rebuild color-dependent resources only after the destination display is confirmed, use reviewed conversions rather than device-specific guesses, and keep settings deterministic after reconnects. Diagnostics should use synthetic swatches and must not retain pointer paths, display identifiers, window content, or application context.
