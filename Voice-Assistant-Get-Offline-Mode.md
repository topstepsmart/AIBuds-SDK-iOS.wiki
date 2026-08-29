# Get and Set On-Device Mode

Read the active on-device voice-assistant mode and request a mode supported by the device capability.

## Prerequisites

- The device is connected and conforms to [`OnDeviceVoiceAssistantAPI`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/e2f78c2a56ef0ce2).
- `onDeviceVoiceAssistantCapability` is not `.none`.
- The target mode is compatible with the reported capability and is not `.unknown`.

## API Reference

### Framework

`AIBuds.xcframework`

### Declaration

### Swift

```swift
/// The protocol for the on-device voice assistant API.
protocol OnDeviceVoiceAssistantAPI: DeviceAPI {
    /// The current mode of the on-device voice assistant.
    var onDeviceVoiceAssistantMode: OnDeviceVoiceAssistantMode { get }

    /// Sets the mode of the on-device voice assistant.
    /// - Parameters:
    ///   - mode: The desired mode to set.
    ///   - completion: Called when the operation completes.
    ///     - success: `true` when the operation succeeds.
    ///     - error: Error details on failure; otherwise `nil`.
    func setOnDeviceVoiceAssistantMode(_ mode: OnDeviceVoiceAssistantMode,
                                   completion: AIBudsCompletionHandler?)
}
```

### Objective-C

```objectivec
/// The protocol for the on-device voice assistant API.
@protocol AIBudsOnDeviceVoiceAssistantAPI <AIBudsDeviceAPI>
/// The current mode of the on-device voice assistant.
@property(nonatomic, readonly) AIBudsOnDeviceVoiceAssistantMode onDeviceVoiceAssistantMode;

/// Sets the mode of the on-device voice assistant.
/// - Parameters:
///   - mode: The desired mode to set.
///   - completion: Called when the operation completes.
///     - success: `YES` when the operation succeeds.
///     - error: Error details on failure; otherwise `nil`.
- (void)setOnDeviceVoiceAssistantMode:(enum AIBudsOnDeviceVoiceAssistantMode)mode
                           completion:(AIBudsCompletionHandler _Nullable)completion;
@end
```

See [`onDeviceVoiceAssistantMode`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/d50894df55fb265a), [`setOnDeviceVoiceAssistantMode`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/275867ce0785f033), and [`OnDeviceVoiceAssistantMode`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/7b680ce88a43627a).

### Compatible Modes

| Capability | Modes to present |
| --- | --- |
| `.none` | No mode controls |
| `.keywordWakeup` | `.disabled`, `.basic` |
| `.common` | `.disabled`, `.basic`, `.advanced` |

## Usage Examples

### Swift

```swift
guard let voiceAssistant = device as? OnDeviceVoiceAssistantAPI else {
    print("On-device voice assistant is not supported")
    return
}

print("Current mode: \(voiceAssistant.onDeviceVoiceAssistantMode)")

guard voiceAssistant.onDeviceVoiceAssistantCapability == .common else {
    print("Advanced mode is not supported")
    return
}

voiceAssistant.setOnDeviceVoiceAssistantMode(.advanced) { success, error in
    guard success else {
        print(error?.localizedDescription ?? "Unable to change mode")
        return
    }
    print("Mode changed to advanced")
}
```

### Objective-C

```objectivec
id<AIBudsOnDeviceVoiceAssistantAPI> voiceAssistant =
    (id<AIBudsOnDeviceVoiceAssistantAPI>)self.device;

if (![voiceAssistant conformsToProtocol:@protocol(AIBudsOnDeviceVoiceAssistantAPI)]) {
    NSLog(@"On-device voice assistant is not supported");
    return;
}

NSLog(@"Current mode: %ld", (long)voiceAssistant.onDeviceVoiceAssistantMode);

if (voiceAssistant.onDeviceVoiceAssistantCapability !=
    AIBudsOnDeviceVoiceAssistantCapabilityCommon) {
    NSLog(@"Advanced mode is not supported");
    return;
}

[voiceAssistant
    setOnDeviceVoiceAssistantMode:AIBudsOnDeviceVoiceAssistantModeAdvanced
                       completion:^(BOOL success, NSError *error) {
                           if (!success) {
                               NSLog(@"%@", error.localizedDescription ?: @"Unable to change mode");
                               return;
                           }
                           NSLog(@"Mode changed to advanced");
                       }];
```

## Notes

- `.unknown` represents unavailable state and must not be sent as a target mode.
- A successful callback confirms the request. Refresh UI from the device property or mode-change delegate callback.
- `.advanced` includes call-state voice control and should only be offered for `.common` capability.
