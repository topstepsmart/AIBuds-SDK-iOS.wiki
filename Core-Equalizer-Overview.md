# Equalizer Overview

Use the device-provided equalizer settings to show available audio profiles and apply a selected setting. Equalizer support is optional, so first check that the connected device conforms to [`DeviceEqualizerAPI`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/e1a9dd6faca428c1).

## What You Can Do

- Read the settings currently available on the device through [`allEQSettings`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/ec87ac29aea97a47).
- Read the active setting through [`eqSetting`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/5dac60876fec09d2).
- Apply an [`EQSettingModel`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/8bc46a684758e517) using [`setEqualizer`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/951dc5e62fc63b34).

## Important Behavior

The settings returned by `allEQSettings` are the authoritative list for the connected device. Show that list to the user and pass the selected model back to the SDK when possible.

For custom EQ, use a custom slot returned in `allEQSettings` and preserve that setting's band count. [`customSetting`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/ffd6f21cc788462e) maps its zero-based slot to the public `customModeStart`, validates the transport gain range defined by `minimumGain...maximumGain`, and returns `nil` for invalid input. `defaultBandCount` applies to built-in presets; a connected device may report a different custom band count.

## Available Guides

> Browse the generated Wiki navigation for the pages in this section.
