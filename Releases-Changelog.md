# CHANGELOG

## Release — Build 20261223001 (2026-12-23)

## V1.0.1-beta.38

- Fixed an issue that could cause the app to crash due to excessive memory usage.

## Release — Build 20261218001 (2026-12-18)

## V1.0.1-beta.37

- Bump MagicHelper SDK to 2.15.0.
- Improved compatibility with battery data formats used by dual-battery ABMate glasses.

## Release — Build 20261217003 (2026-12-17)

## V1.0.1-beta.36

- Improved compatibility with battery data formats used by dual-battery ABMate glasses.

## Release — Build 20261217002 (2026-12-17)

## V1.0.1-beta.35

- **Breaking change:** Removed `DeviceCameraAPI.requestQueryVideoRecordDirectionInfo(_:)` (Objective-C: `requestQueryVideoRecordDirectionInfoWithCompletion:`). Read `videoRecordDirectionInfo` when the device is ready and use `device(_:didVideoRecordDirectionInfoChanged:)` for subsequent updates. The property may be `nil` if the information is unavailable.

## Release — Build 20261217001 (2026-12-17)

## V1.0.1-beta.34

- Apps can now query the current video recording orientation on compatible ABMate devices and check whether the device supports switching between portrait and landscape.

## Release — Build 20261216001 (2026-12-16)

## V1.0.1-beta.33

- Apps can now access the current resolution setting for AI recognition photos on compatible ABMate devices.
- Exposed additional capabilities of ABMate devices.

## Release — Build 20261215001 (2026-12-15)

## V1.0.1-beta.32

- Added callbacks that let apps handle requests from compatible ABMate devices to start or stop AI audio recording on site or during a call.
- Streaming AI summaries can now include an HTML mind map in the final result when the service supports it.
- Fixed an issue where language validation could ignore differences in language support across speech recognition, simultaneous interpretation, and text translation.

## Release — Build 20261214001 (2026-12-14)

## V1.0.1-beta.31

- **Breaking change:** Replaced `AIBudsAISDK.allSupportedLanguages(for:)` with `AIBudsAISDK.fetchSupportedLanguages(for:scenario:completion:)`. In Objective-C, replace `allSupportedLanguagesForVendor:` with `fetchSupportedLanguagesForVendor:scenario:completion:`. Specify the vendor and scenario.

## Release — Build 20261212001 (2026-12-12)

## V1.0.1-beta.30

- Added support for compatible dual-battery ABMate glasses. `batteryStatusInfo` reports two entries, `.leftGlassesTemple` and `.rightGlassesTemple`, each with its own battery level and charging state. Left and right are from the wearer's perspective. Single-battery glasses continue to report `.glass`.

## Release — Build 20261211001 (2026-12-11)

## V1.0.1-beta.29

- Fixed an ABMate firmware update timeout (error `4019`) that could occur when StarBurst bridge commands shared the Bluetooth connection. The SDK now resumes sending queued firmware packets in order after a bridge write completes.

## Release — Build 20261210001 (2026-12-10)

## V1.0.1-beta.28

- Improved ABMate media file importing so a Bluetooth disconnection no longer aborts an in-progress import: downloads over the device hotspot keep running, device-side cleanup resumes after reconnection, and the import ends only if the device stays unreachable for 60 seconds or the hotspot closes.
- Added `mediaFileImportSuspended` and `mediaFileImportSuspendedTimeout` error codes so apps can distinguish an import that is waiting for the device to reconnect from one that has failed.

## Release — Build 20261208001 (2026-12-08)

## V1.0.1-beta.27

- Fixed an issue where JPEG live streaming on ABMate devices could fail to restart after a Bluetooth disconnection and reconnection because the previous session was still considered active.

## Release — Build 20261206001 (2026-12-06)

## V1.0.1-beta.26

- Fixed an issue where video recording callbacks were not triggered for ABMate devices after restarting the app.

## Release — Build 20261205002 (2026-12-05)

## V1.0.1-beta.25

- Added callbacks for video recordings streamed from compatible ABMate devices without onboard storage, providing original media, decoded images and audio, timestamps, and recording status.

## Release — Build 20261205001 (2026-12-05)

## V1.0.1-beta.24

- Fixed a crash when receiving JPEG live streams from compatible ABMate devices, including streams with audio.

## Release — Build 20261201001 (2026-12-01)

## V1.0.1-beta.23

- Apps can now check whether an ABMate device has a camera without onboard storage, in which case photos must be captured instantly and streamed as JPEG instead of being saved on the device.
- Apps can now check whether an ABMate device uses dual-microphone directional pickup, where calls and AI conversations work only when the user is wearing the glasses.

## Release — Build 20261127001 (2026-11-27)

## V1.0.1-beta.22

- Canceling an ABMate media import now stops further downloads but keeps downloaded files and lets video stabilization finish. Once device transfer is complete, the remaining local processing cannot be canceled.

## Release — Build 20261125001 (2026-11-25)

## V1.0.1-beta.21

- Fixed an issue where initiating a Bluetooth connection before the SDK finished loading stored devices could cause the connection callback to lose its peripheral reference, breaking subsequent service discovery and authentication.

## Release — Build 20261123001 (2026-11-23)

## V1.0.1-beta.20

- Added support for right touch panel slide gestures on compatible ABMate devices.
- Renamed the touch panel slide operations to `leftTouchSlideBackwardToForward` and `leftTouchSlideForwardToBackward` (previously `touchSlideBackwardToForward` and `touchSlideForwardToBackward`); existing integrations must update references to the new names.
- Added a whisper mode toggle function that apps can assign to a device button or gesture on compatible devices.

## Release — Build 20261118001 (2026-11-18)

## V1.0.1-beta.19

- Fixed an issue where ABMate devices could return outdated device information and status after disconnecting and reconnecting.

## Release — Build 20261117001 (2026-11-17)

## V1.0.1-beta.18

- Increased the per-file download timeout for ABMate media imports from 5 to 30 minutes, allowing more time to transfer large files.

## Release — Build 20261116001 (2026-11-16)

## V1.0.1-beta.17

- Apps can now check whether an ABMate device allows audio recording, video recording, and file transfers while charging.

## Release — Build 20261114001 (2026-11-14)

## V1.0.1-beta.16

- Added support for setting AI recognition photo resolution, 12/24-hour time display, and video recording orientation on compatible ABMate devices.

## Release — Build 20261106001 (2026-11-06)

## V1.0.1-beta.15

- Added support for additional ABMate devices.

## Release — Build 20261105001 (2026-11-05)

## V1.0.1-beta.14

- ABMate devices now support three additional AI solutions: WatchFun (WoQi), XKSmart (YanJie), and TopStep.
- Fixed the casing of the StarBurst `music.pause` intent alias so pause commands map correctly to stop playback.

## Release — Build 20261013001 (2026-10-13)

## V1.0.1-beta.13

- Added support for mapping specific StarBurst audio-recording and video-recording intents in Spanish-language contexts to the existing intent command set.

## Release — Build 20261009001 (2026-10-09)

## V1.0.1-beta.12

- Added support for mapping StarBurst music pause intents to stop-playback intents.

## Release — Build 20260928001 (2026-09-28)

## V1.0.1-beta.11

- Fixed an issue where an AI response containing no playable voice data could leave the playback state active and prevent subsequent user speech from starting a new question.

## Release — Build 20260922001 (2026-09-22)

## V1.0.1-beta.10

- Raised the minimum supported iOS version to 15.0 for Xcode 27 compatibility; integrating apps must update their deployment target accordingly.
- Added support for Jieli glasses without onboard storage, including receiving captured photos directly over Bluetooth.
- Fixed device type recognition for audio glasses.
- Added support for JPEG live streams with audio on compatible devices, providing both Opus audio and decoded PCM data.
- Updated the JPEG live streaming start API to include `opusDataReceivedHandler`; existing calls must supply this argument, using `nil` if audio is not needed.
- Added RTMP publishing from JPEG frames and PCM audio through the Live Stream SDK and the iOS Flutter plugin bridge.
- Bump MagicHelper SDK to 2.13.2 to fix a crash in the SDK.

## Release — Build 20260909001 (2026-09-09)

## V1.0.1-beta.9

- Bump MagicHelper SDK to 2.13.1.

## Release — Build 20260907001 (2026-09-07)

## V1.0.1-beta.8

- Fixed an issue that could cause apps to crash during Jieli OTA updates.
- Improved media file importing so hotspot disconnections during an import now terminate the operation and invoke the completion callback with an error.

## Release — Build 20260903001 (2026-09-03)

## V1.0.1-beta.7

- Fixed an issue where voice data callbacks were not invoked during AI chat sessions.

## Release — Build 20260902002 (2026-09-02)

## V1.0.1-beta.6

- Added support for the FitCloud Pro and Jieli OTA protocols.
- Improved Swift 6 compatibility for the Live Stream Flutter plugin.

## Release — Build 20260902001 (2026-09-02)

## V1.0.1-beta.5

- Enhanced AI Asking capabilities.
- Improved AI service compatibility.
- Bundled ZipZap with the SDK to address security vulnerabilities in the upstream ZipZap SDK.

## Release — Build 20260830001 (2026-08-30)

## V1.0.1-beta.4

- Apps can now check whether the connected device supports the find-device feature.
- Added the following device information:
  - Image-enhancement post-processing algorithm currently in use.
  - Recommended maximum recording duration options for video and audio.
  - Minimum battery level required for taking photos, recording video or audio, and transferring files.

## Release — Build 20260829001 (2026-08-29)

## V1.0.1-beta.3

- Improved media file importing and video stabilization to reduce excessive memory and CPU usage and prevent related app crashes.
- Enhanced the file import demo with a before-and-after view for comparing video stabilization results.
- Added a new API to format device media storage by deleting all media files.

## Release — Build 20260826002 (2026-08-26)

## V1.0.1-beta.2

- Added support for over-ear headphones, allowing them to be recognized and their battery levels to be interpreted correctly.
- Refined device capability definitions and added information about the device’s hardware configuration.
- Improved SDK stability.

## Release — Build 20260826001 (2026-08-26)

## V1.0.1-beta.1

- Improved speech input language selection for AI features by preferring an exact regional match, then another supported variant of the same language, and finally the service's default language. When no input language is specified, applicable services apply the same matching rules to the device's system language.

## Release — Build 20260824001 (2026-08-24)

## V1.0.0

- Initial release of the AIBuds SDK.
