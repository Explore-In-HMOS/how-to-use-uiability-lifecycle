# How To Use UIAbility Lifecycle on HarmonyOS?

HarmonyOS smart watch codelab that records `UIAbility` lifecycle callbacks (`onCreate`, `onWindowStageCreate`, `onForeground`, `onBackground`, `onWindowStageDestroy`, `onDestroy`) and `windowStageEvent` changes into an in-memory log, and shows the log on one page with a Refresh button. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one page |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Ability Kit (`UIAbility`), ArkUI (`window.WindowStage`), Performance Analysis Kit, Core File Kit (template backup ability) |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | Lifecycle callbacks that write to the log; subscribes to `windowStageEvent` and unsubscribes in `onWindowStageDestroy` |
| `entry/src/main/ets/common/util/LifecycleLog.ets` | Static log store: newest first, at most 20 entries, timestamped |
| `entry/src/main/ets/pages/Index.ets` | Title, Refresh button, scrollable log list |
| `entry/src/main/ets/common/constants/CommonConstants.ets` | Layout constants (not imported by the page) |
| `entry/src/main/resources/base/element/` | Strings, floats and colors used by the page |

## How it works

- The log is a static array in the process; it is lost when the process ends, so `onDestroy` entries are only visible if the process survives.
- The page copies the log only on Refresh (`updateLog`); it does not observe new entries.
- Both importers use the path `../common/util/LifeCycleLog`, but the file is `LifecycleLog.ets`. With `caseSensitiveCheck: true` this does not resolve; align the import with the file name before building.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator, send the app to the background and back, then tap Refresh. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Unsubscribe every `windowStage.on(...)` listener in `onWindowStageDestroy`.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
