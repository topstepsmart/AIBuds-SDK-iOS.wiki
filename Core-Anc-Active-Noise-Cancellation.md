# Active Noise Cancellation

Read the current ANC settings from a connected device and update its mode, gains, or fade behavior.

## Prerequisites

- The device is connected and ready.
- The device conforms to [`DeviceANCAPI`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/d4ba8963d10d2678).
- `ancMode` is not `.unknown` before enabling ANC controls.

## API Reference

### Framework

`AIBuds.xcframework`

### Import

### Swift

```swift
import AIBuds
import AIBudsFoundation
```

### Objective-C

```objc
#import <AIBuds/AIBuds.h>
#import <AIBuds/AIBuds-Swift.h>
```

### Protocol

The settings and commands are defined by [`DeviceANCAPI`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/d4ba8963d10d2678).

### Swift

```swift
/// The protocol for device API that supports Active Noise Cancellation (ANC).
protocol DeviceANCAPI: DeviceAPI {
    /// The current Active Noise Cancellation (ANC) mode of the device.
    var ancMode: ANCMode { get }

    /// The current ANC gain value of the device.
    var ancGain: NSNumber? { get }

    /// The current transparency gain value of the device.
    var transparencyGain: NSNumber? { get }

    /// Indicates whether the ANC fade feature is currently enabled.
    var isAncFadeOn: Bool { get }

    /// Sets the Active Noise Cancellation (ANC) mode for the device.
    /// - Parameters:
    ///   - mode: The desired ANC mode to apply.
    ///   - completion: A closure that is called when the operation completes.
    ///     - success: Indicates whether the operation completed successfully.
    ///     - error: An optional error object that provides details if the operation failed; `nil` if the operation succeeded.
    func setAncMode(
        _ mode: ANCMode,
        completion: AIBudsCompletionHandler?
    )

    /// Sets the ANC gain value for the device.
    /// - Parameters:
    ///   - ancGain: The desired ANC gain value to apply.
    ///   - completion: A closure that is called when the operation completes.
    ///     - success: Indicates whether the operation completed successfully.
    ///     - error: An optional error object that provides details if the operation failed; `nil` if the operation succeeded.
    func setAncGain(
        _ ancGain: Int,
        completion: AIBudsCompletionHandler?
    )

    /// Sets the transparency gain value for the device.
    /// - Parameters:
    ///   - transparencyGain: The desired transparency gain value to apply.
    ///   - completion: A closure that is called when the operation completes.
    ///     - success: Indicates whether the operation completed successfully.
    ///     - error: An optional error object that provides details if the operation failed; `nil` if the operation succeeded.
    func setTransparencyGain(
        _ transparencyGain: Int,
        completion: AIBudsCompletionHandler?
    )

    /// Enables or disables the ANC fade feature for the device.
    /// - Parameters:
    ///   - isOn: A Boolean value indicating whether to enable (`true`) or disable (`false`) the ANC fade feature.
    ///   - completion: A closure that is called when the operation completes.
    ///     - success: Indicates whether the operation completed successfully.
    ///     - error: An optional error object that provides details if the operation failed; `nil` if the operation succeeded.
    func setAncFadeOn(
        _ isOn: Bool,
        completion: AIBudsCompletionHandler?
    )
}
```

### Objective-C

```objc
/// The protocol for device API that supports Active Noise Cancellation (ANC).
@protocol AIBudsDeviceANCAPI <AIBudsDeviceAPI>
    /// The current Active Noise Cancellation (ANC) mode of the device.
    @property (nonatomic, readonly) enum AIBudsANCMode ancMode;

    /// The current ANC gain value of the device.
    @property (nonatomic, readonly, strong) NSNumber * _Nullable ancGain;

    /// The current transparency gain value of the device.
    @property (nonatomic, readonly, strong) NSNumber * _Nullable transparencyGain;

    /// Indicates whether the ANC fade feature is currently enabled.
    @property (nonatomic, readonly) BOOL isAncFadeOn;

    /// Sets the Active Noise Cancellation (ANC) mode for the device.
    /// - Parameters:
    ///   - mode: The desired ANC mode to apply.
    ///   - completion: A closure that is called when the operation completes.
    ///     - success: Indicates whether the operation completed successfully.
    ///     - error: An optional error object that provides details if the operation failed; `nil` if the operation succeeded.
    - (void)setAncMode:(enum AIBudsANCMode)mode
        completion:(AIBudsCompletionHandler _Nullable)completion;

    /// Sets the ANC gain value for the device.
    /// - Parameters:
    ///   - ancGain: The desired ANC gain value to apply.
    ///   - completion: A closure that is called when the operation completes.
    ///     - success: Indicates whether the operation completed successfully.
    ///     - error: An optional error object that provides details if the operation failed; `nil` if the operation succeeded.
    - (void)setAncGain:(NSInteger)ancGain
        completion:(AIBudsCompletionHandler _Nullable)completion;

    /// Sets the transparency gain value for the device.
    /// - Parameters:
    ///   - transparencyGain: The desired transparency gain value to apply.
    ///   - completion: A closure that is called when the operation completes.
    ///     - success: Indicates whether the operation completed successfully.
    ///     - error: An optional error object that provides details if the operation failed; `nil` if the operation succeeded.
    - (void)setTransparencyGain:(NSInteger)transparencyGain
        completion:(AIBudsCompletionHandler _Nullable)completion;

    /// Enables or disables the ANC fade feature for the device.
    /// - Parameters:
    ///   - isOn: A Boolean value indicating whether to enable (`true`) or disable (`false`) the ANC fade feature.
    ///   - completion: A closure that is called when the operation completes.
    ///     - success: Indicates whether the operation completed successfully.
    ///     - error: An optional error object that provides details if the operation failed; `nil` if the operation succeeded.
    - (void)setAncFadeOn:(BOOL)isOn
        completion:(AIBudsCompletionHandler _Nullable)completion;
@end
```

### Properties

| Property | Type | Description |
| --- | --- | --- |
| [`ancMode`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/4cb6e8340bf7511f) | [`ANCMode`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/7ac18352c7f524bb) | Current ANC mode. |
| [`ancGain`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/d8973aa037dd8a1a) | `NSNumber?` | Current ANC gain, or `nil` when unavailable. |
| [`transparencyGain`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/315e6fef9f77b885) | `NSNumber?` | Current transparency gain, or `nil` when unavailable. |
| [`isAncFadeOn`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/e1909ee09a1ec17d) | `Bool` / `BOOL` | Whether ANC fade is enabled. |

### Instance Methods

| Method | Purpose |
| --- | --- |
| [`setAncMode`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/e2ff2aacc5ed41d5) | Change the ANC mode. |
| [`setAncGain`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/c9f5bb1f2ee444aa) | Change the ANC gain. |
| [`setTransparencyGain`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/ecfac7193ea28c5a) | Change the transparency gain. |
| [`setAncFadeOn`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/84b76952e7074c60) | Enable or disable ANC fade. |

### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `mode` | `ANCMode` / `AIBudsANCMode` | `.normal`, `.anc`, or `.transparency`. Do not set `.unknown`. |
| `ancGain` | `Int` / `NSInteger` | Desired ANC gain. The current Demo uses `0...100`; the public SDK does not yet guarantee a universal range. |
| `transparencyGain` | `Int` / `NSInteger` | Desired transparency gain. The current Demo uses `0...100`; the public SDK does not yet guarantee a universal range. |
| `isOn` | `Bool` / `BOOL` | Whether ANC fade should be enabled. |
| `completion` | `AIBudsCompletionHandler?` | Optional completion callback. |

The methods return no value directly. Their completion callback receives `success` and an optional `NSError`.

## Usage Examples

### Read Current Settings

### Swift

```swift
import AIBuds

guard let device = device as? DeviceANCAPI,
      device.ancMode != .unknown else {
    print("Device does not support ANC")
    return
}

print("Mode: \(device.ancMode)")
print("ANC gain: \(device.ancGain?.intValue.description ?? "Unavailable")")
print("Transparency gain: \(device.transparencyGain?.intValue.description ?? "Unavailable")")
print("ANC fade: \(device.isAncFadeOn)")
```

### Objective-C

```objc
#import <AIBuds/AIBuds.h>
#import <AIBuds/AIBuds-Swift.h>

id<AIBudsDeviceANCAPI> device = (id<AIBudsDeviceANCAPI>)self.device;
if (![device conformsToProtocol:@protocol(AIBudsDeviceANCAPI)] ||
    device.ancMode == AIBudsANCModeUnknown) {
    NSLog(@"Device does not support ANC");
    return;
}

NSLog(@"Mode: %ld", (long)device.ancMode);
NSLog(@"ANC gain: %@", device.ancGain ?: @"Unavailable");
NSLog(@"Transparency gain: %@", device.transparencyGain ?: @"Unavailable");
NSLog(@"ANC fade: %@", device.isAncFadeOn ? @"On" : @"Off");
```

### Change ANC Mode

### Swift

```swift
device.setAncMode(.anc) { success, error in
    guard success else {
        print("Failed to change ANC mode: \(error?.localizedDescription ?? "Unknown error")")
        return
    }
    print("ANC mode updated")
}
```

### Objective-C

```objc
[device setAncMode:AIBudsANCModeAnc completion:^(BOOL success, NSError * _Nullable error) {
    if (!success) {
        NSLog(@"Failed to change ANC mode: %@", error.localizedDescription);
        return;
    }
    NSLog(@"ANC mode updated");
}];
```

### Change Gain and Fade

The following values follow the current SDK Demo. Revisit them when the SDK publishes device-specific gain limits.

### Swift

```swift
device.setAncGain(60, completion: nil)
device.setTransparencyGain(40, completion: nil)
device.setAncFadeOn(true, completion: nil)
```

### Objective-C

```objc
[device setAncGain:60 completion:nil];
[device setTransparencyGain:40 completion:nil];
[device setAncFadeOn:YES completion:nil];
```

## Error Handling

If a command fails, restore the UI to the values currently exposed by the device and surface the callback error when available. The public API does not define ANC-specific error codes.
