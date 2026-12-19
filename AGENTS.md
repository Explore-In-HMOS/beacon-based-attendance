# Beacon Based Attendance

Smart wearable (HarmonyOS watch) attendance app driven by an iBeacon. A splash screen requests the Bluetooth permission and opens the dashboard; tapping the dashboard starts a BLE scan for up to 15 seconds, and when the configured beacon UUID is seen the first detection of the day records the check-in and a later one the check-out. Today's record and a 30-day history are kept in Preferences and shown on the history page. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` in every module |
| Language | ArkTS with ArkUI, Stage model; one `@Entry` page hosting a `Navigation` stack (`NavigationManager.pageInfos`); MVVM with immutable state objects (`state.with({...})`) and listeners |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Modules | `entry` (HAP); `core` and `feature/dashboard` (HSP, `type: shared`); `feature/splash` and `feature/history` (HAR), linked with `file:` in `oh-package.json5` |
| Kits | Connectivity Kit (`ble`), ArkData (`@ohos.data.preferences`), Ability Kit (`abilityAccessCtrl`), Basic Services Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.ACCESS_BLUETOOTH` (`when: always`), requested at runtime by `SplashViewModel` through `PermissionManager` |
| Bundle name | `com.hmosdemos.wearable.beacon_based_attendance` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` root; `routeMap` maps `splash`, `dashboard`, `history` to the feature views |
| `core/src/main/ets/bluetooth/BleManager.ets` | Singleton: `startBLEScan` filtered on manufacturer id `0x004C` (Apple), low-power duty, `parseIBeacon` (UUID, major, minor, tx power), `measureDistance` |
| `core/src/main/ets/storage/StorageManager.ets` | Preferences file `smart_ad_beacon_storage`; models saved as JSON with an `expireAt` (`saveModelWithExpiry`, `getModelWithExpiry`) |
| `core/src/main/ets/permission/PermissionManager.ets` | Check and request permissions |
| `core/src/main/ets/navigation/NavigationManager.ets`, `logger/LogManager.ets`, `base/` | Shared `NavPathStack`, logging, `BaseModel`, `Duration` |
| `feature/splash/src/main/ets/` | Permission request, then `replacePath` to `dashboard` |
| `feature/dashboard/src/main/ets/viewmodel/DashboardViewModel.ets` | Scan, beacon match, check-in and check-out logic, 15 s "Not in range" timeout |
| `feature/dashboard/src/main/ets/utils/constants/` | Cache keys `attandanceToday`, `attandanceList`; route names |
| `feature/history/src/main/ets/` | History list view and view model |

## Before it runs

- The beacon UUID is hard-coded in `DashboardViewModel.onTouch()` (`58304cb1-1df0-43f9-b9ee-4cd4271f8070`); set it to your beacon's UUID or advertise that UUID from a beacon simulator.
- Only Apple iBeacon frames (manufacturer `0x004C`, prefix `02 15`) are parsed; Eddystone and other formats are ignored.
- Needs a physical watch with Bluetooth; the emulator cannot scan.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` (the HSP modules are packaged with the app).
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Feature modules import shared code from `core` by path (`core/src/main/ets/...`); keep BLE, storage and permissions there.
- The misspelling `attandance` is used in class names, files and storage keys; renaming the keys loses saved data.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
