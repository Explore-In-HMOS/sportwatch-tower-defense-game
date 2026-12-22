# Tower Defense Game

SportWatch tower defense game drawn on one Canvas page. A tower in the center shoots the closest enemy automatically; enemies come from the screen edge and get stronger over time. Every fifth kill opens a menu to raise attack speed, damage or HP. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 5.1.0(18) compatible, 6.0.0(20) target (`build-profile.json5`) |
| System modules | None; Canvas 2D context only |
| Permissions | None |
| Supported devices | Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, page list |
| `entry/src/main/js/MainAbility/pages/index/index.js` | The whole game: state, timers, movement, menus, drawing |
| `entry/src/main/js/MainAbility/pages/index/index.hml` | The `canvas` element with the touch handler |
| `entry/build-profile.json5` | Entry module build options |

## Before it runs

- Known issue (in the README): the UI is drawn with the Canvas component. It runs as expected on the SportWatch emulator, but Canvas rendering does not work reliably on physical SportWatch devices. Test on the emulator.
- The canvas and all coordinates are fixed to a 454 x 454 screen.

## How the game works

| Part | Detail |
|---|---|
| `gameLoop` | `setTimeout` loop at about 16 ms; moves everything by elapsed time, then draws |
| `spawnLoop` | Chained `setTimeout`; the interval falls from 2,000 to 400 ms, enemy HP and damage grow with `time` |
| `shootLoop` | `setInterval` with `attackSpeed` ms (800 at the start) |
| Upgrades | Attack speed x 0.9, damage + 1, HP + 5 |
| Game over | `playerHp` (20 at the start) reaches 0 |

- `gameRunning = false` stops all three loops; `startGame()` starts them again after an upgrade or restart.
- The `gameLoop` timeout has no stored handle and there is no `onHide`. `onShow` starts a new game without stopping a running loop, so a second loop can run in parallel after the page is shown again.
- Menus are drawn with coordinates scaled by 454 / 340, but `onCanvasTouch` tests the unscaled numbers (after subtracting 50 from `globalY`). Drawn buttons and touch areas overlap only in part; share one set of coordinates when you change them.

## Build and run

1. Open the repository root in DevEco Studio 6.0.0 or later and let it sync.
2. `signingConfigs` in `build-profile.json5` is empty. Set up signing locally in DevEco Studio before installing on a device.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a SportWatch emulator: [Previewer and emulator](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#4-previewer-and-emulator). For a physical device, see [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch) and the Canvas limitation above.

There are no automated tests in this repo.

## Conventions

- Lite JS only: no `@kit.*` imports, no ArkUI components. Prefer `@system.*` modules.
- Clear the spawn and attack timers whenever the game pauses or ends.
- New pages must be added to `module.js[0].pages` in `config.json`; the first entry is the start page.
- Write "SportWatch" in this repo. Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", with no suffix and in this exact casing.
- The first line of `README.md` is the catalog index note; keep it first. The "Known issue" note stays right below it.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
