# Camera Overview

Use [`DeviceCameraAPI`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/c6f5520d9671e97c) to read camera information and request photo or video capture on a connected device.

## Camera APIs

- Read `cameraFirmwareVersion` and `maxVideoRecordDuration` directly from the device.
- Set the maximum video recording duration in minutes.
- Start photo taking with [`CaptureMode`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/a6d2f2ba7bfbf386) `.camera` or `.ai`, then stop the photo-taking session.
- Start or stop video recording.

Photo and video requests return device status codes. They do not return an app-local media path. Transfer captured media separately with the Media File Import APIs.

## Available Guides

> Browse the generated Wiki navigation for the pages in this section.
