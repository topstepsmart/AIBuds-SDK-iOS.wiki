# Record Video

Request the connected device to start or stop video recording.

## Prerequisites

- The device is connected and conforms to [`DeviceCameraAPI`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/c6f5520d9671e97c).
- If the recording will be saved on the device, make sure it has enough free storage.

## API Reference

### Protocol

### Swift

```swift
/// The protocol for device API that supports camera.
protocol DeviceCameraAPI: DeviceAPI {
    /// Requests to start video recording.
    /// - Parameters:
    ///   - completion: A closure that is called when the operation completes.
    ///     - success: `true` if the operation was successful; otherwise `false`.
    ///     - statusCode: The status code returned by the device. `nil` if the operation failed.
    ///     - error: An `NSError` object that describes the error that occurred, or `nil` if the operation was successful.
    func requestVideoRecording(_ completion: AIBudsStatusCodeCompletionHandler?)

    /// Requests to stop the current video recording session.
    /// - Parameters:
    ///   - completion: A closure that is called when the operation completes.
    ///     - success: `true` if the operation was successful; otherwise `false`.
    ///     - statusCode: The status code returned by the device. `nil` if the operation failed.
    ///     - error: An `NSError` object that describes the error that occurred, or `nil` if the operation was successful.
    func requestStopVideoRecording(_ completion: AIBudsStatusCodeCompletionHandler?)
}
```

### Objective-C

```objectivec
/// The protocol for device API that supports camera.
@protocol AIBudsDeviceCameraAPI <AIBudsDeviceAPI>
/// Requests to start video recording.
/// - Parameters:
///   - completion: A closure that is called when the operation completes.
///     - success: `true` if the operation was successful; otherwise `false`.
///     - statusCode: The status code returned by the device. `nil` if the operation failed.
///     - error: An `NSError` object that describes the error that occurred, or `nil` if the
///     operation was successful.
- (void)requestVideoRecordingWithCompletion:(AIBudsStatusCodeCompletionHandler _Nullable)completion;

/// Requests to stop the current video recording session.
/// - Parameters:
///   - completion: A closure that is called when the operation completes.
///     - success: `true` if the operation was successful; otherwise `false`.
///     - statusCode: The status code returned by the device. `nil` if the operation failed.
///     - error: An `NSError` object that describes the error that occurred, or `nil` if the
///     operation was successful.
- (void)requestStopVideoRecordingWithCompletion:
    (AIBudsStatusCodeCompletionHandler _Nullable)completion;
@end
```

| Method | Purpose |
| --- | --- |
| [`requestVideoRecording`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/453d52be3596c464) | Start video recording. |
| [`requestStopVideoRecording`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/ac92f10812820379) | Stop video recording. |

## Read the Video Recording Direction

On compatible ABMate devices, read [`videoRecordDirectionInfo`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/2fc6b37792d946a7) in `deviceDidReady(_:)`. A value of `nil` means the information is unavailable. Implement `device(_:didVideoRecordDirectionInfoChanged:)` to receive subsequent updates.

Read `currentDirection` to see the current orientation. Check `isDirectionSwitchSupported` before offering a portrait/landscape switch.

### Swift

```swift
func deviceDidReady(_ device: DeviceConvertible) {
    guard let camera = device as? DeviceCameraAPI,
          let info = camera.videoRecordDirectionInfo else { return }
    print(info.currentDirection, info.isDirectionSwitchSupported)
}

func device(_ device: DeviceConvertible,
            didVideoRecordDirectionInfoChanged info: VideoRecordDirectionInfoModel) {
    print(info.currentDirection, info.isDirectionSwitchSupported)
}
```

### Objective-C

```objectivec
- (void)deviceDidReady:(id<AIBudsDeviceConvertible>)device {
    if (![device conformsToProtocol:@protocol(AIBudsDeviceCameraAPI)]) return;
    id<AIBudsDeviceCameraAPI> camera = (id<AIBudsDeviceCameraAPI>)device;
    AIBudsVideoRecordDirectionInfoModel *info = camera.videoRecordDirectionInfo;
    if (!info) return;
    NSLog(@"Direction: %ld, switching supported: %@",
          (long)info.currentDirection, info.isDirectionSwitchSupported ? @"YES" : @"NO");
}

- (void)device:(id<AIBudsDeviceConvertible>)device
    didVideoRecordDirectionInfoChanged:(AIBudsVideoRecordDirectionInfoModel *)info {
    NSLog(@"Direction: %ld, switching supported: %@",
          (long)info.currentDirection, info.isDirectionSwitchSupported ? @"YES" : @"NO");
}
```

## Set the Video Recording Direction

Use `setVideoRecordDirection(_:completion:)` to request `.landscape` or `.portrait`. A successful response can still report landscape if the device does not support portrait. Check the direction reported by the device after the change.

### Swift

```swift
guard let device = device as? DeviceCameraAPI else { return }

device.setVideoRecordDirection(.portrait) { success, error in
    if !success { print(error?.localizedDescription ?? "Failed to set recording direction") }
}
```

### Objective-C

```objectivec
id<AIBudsDeviceCameraAPI> device = (id<AIBudsDeviceCameraAPI>)self.device;
if ([device conformsToProtocol:@protocol(AIBudsDeviceCameraAPI)]) {
    [device setVideoRecordDirection:AIBudsVideoRecordDirectionPortrait
                         completion:^(BOOL success, NSError *_Nullable error) {
                             if (!success)
                                 NSLog(@"Failed to set recording direction: %@",
                                       error.localizedDescription);
                         }];
}
```

## Usage Examples

### Swift

```swift
guard let device = device as? DeviceCameraAPI else { return }

device.requestVideoRecording { success, statusCode, error in
    guard success else {
        print(error?.localizedDescription ?? "Video recording failed to start")
        return
    }
    print("Video recording started: \(statusCode?.stringValue ?? "Unavailable")")
}

device.requestStopVideoRecording { success, _, error in
    if !success { print(error?.localizedDescription ?? "Video recording failed to stop") }
}
```

### Objective-C

```objectivec
id<AIBudsDeviceCameraAPI> device = (id<AIBudsDeviceCameraAPI>)self.device;
if ([device conformsToProtocol:@protocol(AIBudsDeviceCameraAPI)]) {
    [device requestVideoRecordingWithCompletion:^(
                BOOL success, NSNumber *_Nullable statusCode, NSError *_Nullable error) {
        if (!success)
            NSLog(@"Start failed: %@", error.localizedDescription);
    }];

    [device requestStopVideoRecordingWithCompletion:^(
                BOOL success, NSNumber *_Nullable statusCode, NSError *_Nullable error) {
        if (!success)
            NSLog(@"Stop failed: %@", error.localizedDescription);
    }];
}
```

The start and stop request callbacks report whether the device accepted the command. They do not return a path or resolution. The public API does not let the app select a resolution per request.

## Receive a Streamed Recording

On compatible ABMate devices without onboard storage, the SDK delivers the recording to the app over Bluetooth. Register the optional callbacks on either `DeviceDelegate` or `SDKDelegate` before starting a recording. They also work when recording starts from a device button.

- `device(_:didStartVideoRecordingStream:)` — Signals that the SDK has started receiving media. Use the session identifier to group the packets that follow.
- `device(_:didReceiveVideoRecordingStreamPacket:)` — Delivers a `VideoRecordingStreamPacket` with the original JPEG or Opus data. Decoded image or PCM audio is available when decoding succeeds. Device timestamps may be unavailable, and packet errors do not discard the original data.
- `device(_:didFinishVideoRecordingStream:error:)` — Runs once after the last packet. Check the error to distinguish a clean finish from an interruption. An interrupted session can still contain usable media.

Callbacks arrive in order on a background serial queue for each device. Hand off encoding, file writes, and UI updates to the appropriate queues so the callbacks can return promptly. If the app needs a video file, it must assemble and save the received media.
