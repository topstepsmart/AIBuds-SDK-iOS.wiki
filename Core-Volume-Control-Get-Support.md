# View Volume Capability and Levels

Read the device's volume-setting capability and currently available volume levels.

## Prerequisites

- The device is connected and ready.
- The device conforms to `DeviceVolumeControlAPI`.

## API Reference

### Framework

`AIBuds.xcframework`

### Import

### Swift

```swift
import AIBuds
```

### Objective-C

```objc
#import <AIBuds/AIBuds.h>
#import <AIBuds/AIBuds-Swift.h>
```

### Protocol

### Swift

```swift
/// The protocol for device volume control API.
protocol DeviceVolumeControlAPI: DeviceAPI {
    /// The device's volume-set capability.
    var volumeSetCapability: VolumeSetCapability { get }

    /// Current volumes information of the device, or `nil` if unavailable.
    var volumesInfo: VolumesInfoModel? { get }
}
```

### Objective-C

```objc
/// The protocol for device volume control API.
@protocol AIBudsDeviceVolumeControlAPI <AIBudsDeviceAPI>
    /// The device's volume-set capability.
    @property (nonatomic, readonly) enum AIBudsVolumeSetCapability volumeSetCapability;

    /// Current volumes information of the device, or `nil` if unavailable.
    @property (nonatomic, readonly, strong) AIBudsVolumesInfoModel * _Nullable volumesInfo;
@end
```

### Properties

| Property | Type | Description |
| --- | --- | --- |
| [`volumeSetCapability`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/b3b137f14a8c23ca) | [`VolumeSetCapability`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/3f968ea2fa9296bb) | The volume-setting capability. |
| [`volumesInfo`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/b5d649b333b4f09c) | [`VolumesInfoModel`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/4872071b05570482)? | Current volume values, or `nil` when unavailable. |

### Capability Values

| Value | Meaning in the current SDK |
| --- | --- |
| `.none` | Volume setting is unavailable. |
| `.common` | System-prompt, media, and in-call channels can be set. |
| `.advanced` | The current snapshot can also report local-playback volume; no public local-playback setter is currently available. |

### Volume Information

| Property | Type | Range | Description |
| --- | --- | --- | --- |
| `systemPromptVolume` | `NSNumber?` | 0–100 | Current system-prompt volume. |
| `mediaVolume` | `NSNumber?` | 0–100 | Current media-playback volume. |
| `callVolume` | `NSNumber?` | 0–100 | Current in-call volume. |
| `localPlaybackVolume` | `NSNumber?` | 0–100 | Current local-playback volume; read-only through the current public API. |

## Usage Examples

### Swift

```swift
import AIBuds

guard let device = device as? DeviceVolumeControlAPI else {
    print("Device does not support volume control")
    return
}

print("Capability: \(device.volumeSetCapability)")

if let volumes = device.volumesInfo {
    print("System prompt: \(volumes.systemPromptVolume?.intValue.description ?? "Unavailable")")
    print("Media: \(volumes.mediaVolume?.intValue.description ?? "Unavailable")")
    print("Call: \(volumes.callVolume?.intValue.description ?? "Unavailable")")
    print("Local playback: \(volumes.localPlaybackVolume?.intValue.description ?? "Unavailable")")
}
```

### Objective-C

```objc
#import <AIBuds/AIBuds.h>
#import <AIBuds/AIBuds-Swift.h>

id<AIBudsDeviceVolumeControlAPI> device =
    (id<AIBudsDeviceVolumeControlAPI>)self.device;
if ([device conformsToProtocol:@protocol(AIBudsDeviceVolumeControlAPI)]) {
    AIBudsVolumesInfoModel *volumes = device.volumesInfo;
    NSLog(@"System prompt: %@", volumes.systemPromptVolume);
    NSLog(@"Media: %@", volumes.mediaVolume);
    NSLog(@"Call: %@", volumes.callVolume);
    NSLog(@"Local playback: %@", volumes.localPlaybackVolume);
}
```

## Error Handling

These properties have no completion handler. Handle unsupported protocol conformance, a `nil` model, and individual `nil` channel values without inventing defaults.

## Best Practices

1. **Keep Optional Values Optional**: Do not present `nil` as zero.
2. **Use Capability for UI Decisions**: Hide all write controls for `.none`.
3. **Observe Updates**: Refresh from the `didVolumesChanged` delegate callback when live values are required.

## Notes

- The SDK exposes synchronous properties rather than `getVolumeControlSupport` or a `Result`-based query.
- Local-playback volume is currently readable but not independently writable.
