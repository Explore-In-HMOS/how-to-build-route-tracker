# How to build Route Tracker

HarmonyOS smart watch codelab that shows a Map Kit map with the user's location, lets the user tap the map to set a destination marker, requests a walking, cycling or driving route with `navi`, and plays it back: a runner marker moves along the route, a blue polyline grows behind it, and milestone markers appear at one and two thirds of the distance. A mock route in Istanbul can be used instead of the routing API. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page (`pages/Index`) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | Map Kit (`map`, `mapCommon`, `MapComponent`, `navi`), Location Kit (`geoLocationManager`), Ability Kit (runtime permission request), Basic Services Kit |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.ACCELEROMETER`, `ohos.permission.LOCATION`, `ohos.permission.APPROXIMATELY_LOCATION` (the last two requested at runtime) |
| Bundle | `com.hmosdemos.wearable.how_to_build_route_tracker` |
| Tested on | Huawei Watch 5, DevEco Studio simulator (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Start and Clean/Retry buttons above a 170 vp `MapComponent`; permission check, map click handling, route request, playback timer, milestones, straight-line fallback route |
| `entry/src/main/ets/data/routeConfig.ets` | `ROUTE_SOURCE` (`'api'` or `'mock'`, default `'api'`) and `TRAVEL_MODE` (`'walking'`, `'cycling'`, `'driving'`) |
| `entry/src/main/ets/data/mockRoute.ets` | `MOCK_ROUTE` (8 points), `ROUTE_CAMERA_ZOOM` (17), `ROUTE_PLAYBACK_TICK_MS` (900) |
| `entry/src/main/module.json5` | Device type and permissions |

## Before it runs

- Map Kit needs the app registered in AppGallery Connect with Map Kit enabled, and the signing certificate fingerprint added there. `module.json5` has no `client_id` metadata; add the AGC client ID under `module.metadata` if the map stays blank.
- The bundle name must match the AGC app.
- In `'api'` mode the watch needs a location fix and internet access; Start stays disabled until both a current location and a tapped destination exist.

## How the route works

- `'api'` mode: a map tap moves the projected point into `selectedDestination`; Start calls `navi.get<Mode>Routes` from the current location. `extractBestRoutePoints` probes several result shapes (`routes`, `paths`, `route`, `data`, `steps`); if nothing usable comes back, `buildFallbackRoute` draws a straight line in 8 segments. The secondary button is "Clean".
- `'mock'` mode: Start always plays `MOCK_ROUTE`; the secondary button is "Retry".
- Milestones are only built for routes with at least 4 points. `stopPlayback` clears the interval; it runs in `aboutToDisappear`.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Map Kit needs a manual profile whose fingerprint is registered in AGC (automatic signing works only if its fingerprint is added to AGC).
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or `agconnect-services.json`.
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
