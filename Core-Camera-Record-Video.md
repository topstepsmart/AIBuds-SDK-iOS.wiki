# Record Video

Request the connected device to start or stop video recording.

## Prerequisites

- The device is connected, has available storage, and conforms to [`DeviceCameraAPI`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/c6f5520d9671e97c).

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

## Set the Video Recording Direction

On compatible ABMate devices, use `setVideoRecordDirection(_:completion:)` to request `.landscape` or `.portrait`. Devices without portrait support may return landscape even when portrait is requested. A successful callback means the device returned a valid response, and the SDK cache follows the returned direction.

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

The callbacks report device command status and do not return a video path or resolution. The current public API does not provide per-request resolution selection.
