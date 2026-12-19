# How to Build Advanced Map Overlays

Smart wearable (HarmonyOS watch) codelab for Map Kit overlays on a single full-screen `MapComponent`. "Create Arc" fits the camera to Istanbul, Ankara and a control point and draws a `MapArc`; "Create Route" places two markers and runs an 8-second `TraceOverlay` animation along ten cities from Ankara to Monaco, swapping marker visibility through `animationCallback`. A `MapEventManager` listens to map click and long click, marker events and camera start/move/idle and writes feedback to a status line; a long press clears every overlay. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page with `ArcButton`s |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | Map Kit (`MapComponent`, `map`, `mapCommon`: `addArc`, `addMarker`, `addTraceOverlay`, `LatLngBoundsUtils`, `newLatLngBounds`), ArkUI, Basic Services Kit, Performance Analysis Kit |
| Permissions | None declared |
| Tested on | Huawei Watch 5, Watch Ultimate 2 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | All logic: map setup, `ArcButton`s, event listeners, arc, trace route, clear |
| `entry/src/main/ets/model/TracePoint.ets` | Small point type |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Loads `pages/Index` |

## Before it runs

- Map Kit needs an AppGallery Connect project: enable Map Kit for the app, add the app's signing certificate fingerprint there, and sign with a certificate that matches. The bundle name in `AppScope/app.json5` (`com.hmosdemos.wearable.how_to_build_advanced_map_overlays`) must match the AGC app; change it to your own if you create a new AGC app.
- `module.json5` has no `client_id` metadata; add it (from AGC) if your setup requires it, otherwise the map stays blank.
- The watch needs a network connection for map tiles.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Automatic signing is not enough for Map Kit; use a manual profile whose certificate fingerprint is registered in AGC.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- `isAnimating` is true while the trace runs; camera event handlers skip status updates during the animation and on first load (`isFirstLoad`).
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or `agconnect-services.json` credentials.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
