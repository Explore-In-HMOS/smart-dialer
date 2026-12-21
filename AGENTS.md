# Smart Dialer

HarmonyOS smart watch app that lists the watch contacts in an `ArcList`, adds new ones from a dialog and, on the contact page, reports an outgoing VoIP call to the system with Call Service Kit. It simulates the call states; there is no audio, VoIP backend or cellular call. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a route map |
| SDK | HarmonyOS 5.1.0(18) compatible, no `targetSdkVersion` set (`build-profile.json5`) |
| Kits | Contacts Kit (`contact`), Call Service Kit (`voipCall`), Telephony Kit (`observer`), Image Kit, Ability Kit, Basic Services Kit, ArkUI, Performance Analysis Kit |
| Permissions | `ohos.permission.READ_CONTACTS`, `ohos.permission.WRITE_CONTACTS` |
| System capability | `SystemCapability.Telephony.VoipCallManager` added in `entry/src/main/syscap.json` |
| Tests | Only the DevEco template tests exist (`src/test`, `src/ohosTest`) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Contact list, add dialog, permission requests |
| `entry/src/main/ets/pages/ContactDetail.ets` | Contact data, `reportOutgoingCall`, handling of system call UI events, 60 s dialing timeout |
| `entry/src/main/ets/entryability/VoipCallAbility.ets` | Second ability meant to show the call screen |
| `entry/src/main/ets/model/CallDataManager.ets`, `entry/src/main/ets/model/TypeUtils.ets` | In-memory list of current calls and its item type |
| `entry/src/main/resources/base/profile/router_map.json` | Route `ContactDetail` |

## Before it runs

- The call screen is missing: `VoipCallAbility` loads `pages/VoipCallPage`, which is not in the repo or in `main_pages.json`. Add it before using that ability.
- `ContactDetail.ets` starts the ability with the context stored under `AbilityContext`, which nothing sets, and with an empty `bundleName`. Fill both when you add the call screen.
- The caller name in `VoipCallAttribute` is the fixed text `Jack`; use `this.name` for the selected contact.

## Call flow

- The button calls `voipCall.reportOutgoingCall` with state `DIALING`, then stores the call in `CallDataManager` and `AppStorage` (`voipCallId`, `voipCallState`, `voipCallType`, `voipCallMuteState`).
- `voipCall.on('voipCallUiEvent')` receives answer, reject, hang up and mute from the system UI; each one is reported back with `reportCallStateChange` or `reportCallAudioEventChange`.
- `wipeAllContacts()` in `Index.ets` deletes every contact on the watch. It has no caller; do not wire it to the UI.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch with contacts. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Unregister the `voipCall` and `observer` listeners when the contact page closes; the current code does not.
- Use test contacts only; the app writes to the real contact list.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
