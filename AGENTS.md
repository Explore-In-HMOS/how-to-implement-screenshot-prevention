# How To Implement Screenshot Prevention

HarmonyOS smart watch codelab for window privacy mode: one page with a status ring (protection on or off), a sample "sensitive" card and Enable/Disable buttons. The buttons call `setWindowPrivacyMode` on the app window and read the real state back from `getWindowProperties().isPrivacyMode`; while protection is on, system screenshots and screen recordings of the window come out black. Error code 201 shows a "permission missing" message. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 6.1.1(24), target and compatible (`build-profile.json5`); hvigor model 6.1.1 |
| Kits | ArkUI (`window`), Ability Kit, Basic Services Kit, Performance Analysis Kit (`hilog`) |
| Permissions | `ohos.permission.PRIVACY_WINDOW` |
| Third-party packages | None |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Status ring, sensitive card, Enable/Disable buttons, result message; inits the service in `aboutToAppear`, turns privacy mode off in `aboutToDisappear` |
| `entry/src/main/ets/services/PrivacyWindowService.ets` | `window.getLastWindow`, `setWindowPrivacyMode`, `isPrivacyMode()`; returns `PrivacyResult` (success, real state, error code) |
| `entry/src/main/ets/common/constants/AppConstants.ets` | Log domain and tag, `ERROR_PERMISSION_DENIED` 201, layout percentages |
| `entry/src/main/ets/common/utils/Logger.ets` | `hilog` wrapper |
| `entry/src/main/resources/base/element/string.json` | All UI texts and messages (`status_*`, `card_*`, `btn_*`, `msg_*`) |

## Privacy mode notes

- The UI state always comes from `getWindowProperties()`, not from the button pressed; keep that so a failed call never shows "protected".
- Privacy mode is per window and stays on until turned off; the page resets it when it disappears. Turn it on only for screens that show sensitive data.
- Check the effect with a real system screenshot or recording on the device; the window itself looks unchanged.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later (README: 6.1.1.280); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep UI strings in `string.json`, not hard-coded in the page.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
