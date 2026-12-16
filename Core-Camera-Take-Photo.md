# Take Photos

Start a device photo-taking session with a [`CaptureMode`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/a6d2f2ba7bfbf386), then stop the session when appropriate.

## Prerequisites

- The device is connected and conforms to [`DeviceCameraAPI`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/c6f5520d9671e97c). Devices without onboard storage can push the captured JPEG directly to the app.

## API Reference

### Protocol

### Swift

```swift
/// The protocol for device API that supports camera.
protocol DeviceCameraAPI: DeviceAPI {
    /// Requests to take a photo with the specified capture mode.
    /// - Parameters:
    ///   - mode: The capture mode for photo taking.
    ///   - completion: A closure that is called when the operation completes.
    ///     - success: `true` if the operation was successful; otherwise `false`.
    ///     - statusCode: The status code returned by the device. `nil` if the operation failed.
    ///     - error: An `NSError` object that describes the error that occurred, or `nil` if the operation was successful.
    func requestPhotoTaking(
        withCaptureMode mode: CaptureMode,
        completion: AIBudsStatusCodeCompletionHandler?
    )

    /// Requests to stop the current photo taking session.
    /// - Parameters:
    ///   - completion: A closure that is called when the operation completes.
    ///     - success: `true` if the operation was successful; otherwise `false`.
    ///     - statusCode: The status code returned by the device. `nil` if the operation failed.
    ///     - error: An `NSError` object that describes the error that occurred, or `nil` if the operation was successful.
    func requestStopPhotoTaking(_ completion: AIBudsStatusCodeCompletionHandler?)
}
```

### Objective-C

```objectivec
/// The protocol for device API that supports camera.
@protocol AIBudsDeviceCameraAPI <AIBudsDeviceAPI>
/// Requests to take a photo with the specified capture mode.
/// - Parameters:
///   - mode: The capture mode for photo taking.
///   - completion: A closure that is called when the operation completes.
///     - success: `true` if the operation was successful; otherwise `false`.
///     - statusCode: The status code returned by the device. `nil` if the operation failed.
///     - error: An `NSError` object that describes the error that occurred, or `nil` if the
///     operation was successful.
- (void)requestPhotoTakingWithCaptureMode:(enum AIBudsCaptureMode)mode
                               completion:(AIBudsStatusCodeCompletionHandler _Nullable)completion;

/// Requests to stop the current photo taking session.
/// - Parameters:
///   - completion: A closure that is called when the operation completes.
///     - success: `true` if the operation was successful; otherwise `false`.
///     - statusCode: The status code returned by the device. `nil` if the operation failed.
///     - error: An `NSError` object that describes the error that occurred, or `nil` if the
///     operation was successful.
- (void)requestStopPhotoTakingWithCompletion:
    (AIBudsStatusCodeCompletionHandler _Nullable)completion;
@end
```

| Method | Purpose |
| --- | --- |
| [`requestPhotoTaking`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/d47d479a39c883f2) | Start photo taking in `.camera` or `.ai` mode. |
| [`requestStopPhotoTaking`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/aaa1ceef3b395aef) | Stop the active photo-taking session. |

The request callbacks return `success`, an optional device `statusCode`, and an optional `NSError`. They do not return a photo file path.

## Set the AI Recognition Photo Resolution

On compatible ABMate devices, call `setAIImageResolutionMode(_:completion:)` before starting AI photo capture. The mode selects a fixed resolution:

| Mode | Resolution |
| --- | --- |
| `.ultraFast` | 160×100 |
| `.speed` | 200×125 |
| `.balancedSpeed` | 240×150 |
| `.balancedQuality` | 320×200 |
| `.quality` | 400×300 |
| `.ultraQuality` | 640×400 |

To check the current setting, read [`aiImageResolutionMode`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/4b271f7d2cd4789a) in Swift or [`aiImageResolutionModeValue`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/6b43f6a80a3d5f91) in Objective-C. The Objective-C property returns the raw value of `AIBudsAIImageResolutionMode` as an `NSNumber`. Both properties return `nil` if the mode is unavailable.

### Swift

```swift
guard let device = device as? DeviceCameraAPI else { return }

device.setAIImageResolutionMode(.balancedQuality) { success, error in
    if !success { print(error?.localizedDescription ?? "Failed to set AI photo resolution") }
}
```

### Objective-C

```objectivec
id<AIBudsDeviceCameraAPI> device = (id<AIBudsDeviceCameraAPI>)self.device;
if ([device conformsToProtocol:@protocol(AIBudsDeviceCameraAPI)]) {
    [device setAIImageResolutionMode:AIBudsAIImageResolutionModeBalancedQuality
                          completion:^(BOOL success, NSError *_Nullable error) {
                              if (!success)
                                  NSLog(@"Failed to set AI photo resolution: %@",
                                        error.localizedDescription);
                          }];
}
```

### Instant Photo Callback

Glasses without onboard storage send the captured JPEG to the app over Bluetooth. Implement the optional `device(_:didReceiveInstantPhotoData:error:)` callback on either `DeviceDelegate` or `SDKDelegate` to receive it. Check `error` first and treat missing or empty `photoData` as a failed transfer.

### Swift

```swift
func device(
    _ device: DeviceConvertible,
    didReceiveInstantPhotoData photoData: Data?,
    error: NSError?
) {
    guard error == nil, let photoData, !photoData.isEmpty else { return }
    // Decode or persist the JPEG away from the callback path.
}
```

### Objective-C

```objectivec
- (void)device:(id<AIBudsDeviceConvertible>)device
    didReceiveInstantPhotoData:(NSData *_Nullable)photoData
                         error:(NSError *_Nullable)error {
    if (error || photoData.length == 0)
        return;
    // Decode or persist the JPEG away from the callback path.
}
```

The SDK invokes this callback for supported storage-less glasses after capture. Do not wait for it on devices that save photos to onboard storage, and dispatch UI or Photos-library work to the appropriate queue.

## Usage Examples

### Swift

```swift
guard let device = device as? DeviceCameraAPI else { return }

device.requestPhotoTaking(withCaptureMode: .camera) { success, statusCode, error in
    guard success else {
        print(error?.localizedDescription ?? "Photo request failed")
        return
    }
    print("Photo taking started: \(statusCode?.stringValue ?? "Unavailable")")
}

device.requestStopPhotoTaking { success, _, error in
    if !success { print(error?.localizedDescription ?? "Stop failed") }
}
```

### Objective-C

```objectivec
id<AIBudsDeviceCameraAPI> device = (id<AIBudsDeviceCameraAPI>)self.device;
if ([device conformsToProtocol:@protocol(AIBudsDeviceCameraAPI)]) {
    [device requestPhotoTakingWithCaptureMode:AIBudsCaptureModeCamera
                                   completion:^(BOOL success,
                                                NSNumber *_Nullable statusCode,
                                                NSError *_Nullable error) {
                                       if (!success)
                                           NSLog(@"Photo request failed: %@",
                                                 error.localizedDescription);
                                   }];

    [device requestStopPhotoTakingWithCompletion:^(
                BOOL success, NSNumber *_Nullable statusCode, NSError *_Nullable error) {
        if (!success)
            NSLog(@"Stop failed: %@", error.localizedDescription);
    }];
}
```
