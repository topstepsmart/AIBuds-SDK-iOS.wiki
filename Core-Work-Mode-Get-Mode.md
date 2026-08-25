# Get Work Mode

Read the device's current `WorkMode` value.

## Prerequisites

- The device is connected and ready
- The device supports `DeviceWorkModeAPI`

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
/// The protocol for device work mode API.
protocol DeviceWorkModeAPI: DeviceAPI {
    /// The current work mode of the device.
    var workMode: WorkMode { get }
}
```

### Objective-C

```objc
/// The protocol for device work mode API.
@protocol AIBudsDeviceWorkModeAPI <AIBudsDeviceAPI>
    /// The current work mode of the device.
    @property (nonatomic, readonly) enum AIBudsWorkMode workMode;
@end
```

### Properties

| Property | Type | Description |
| --- | --- | --- |
| `workMode` | `WorkMode` / `AIBudsWorkMode` | The current work mode reported by the device. |

### Return Value

`workMode` is a synchronous read-only property. It does not use a completion handler.

## Usage Examples

### Swift

```swift
import AIBuds

guard let device = device as? DeviceWorkModeAPI else {
    print("Device does not support work modes")
    return
}

switch device.workMode {
case .normal:
    print("Normal mode")
case .game:
    print("Game mode")
@unknown default:
    print("Unknown work mode")
}
```

### Objective-C

```objc
#import <AIBuds/AIBuds.h>
#import <AIBuds/AIBuds-Swift.h>

id<AIBudsDeviceWorkModeAPI> device = (id<AIBudsDeviceWorkModeAPI>)self.device;
if (![device conformsToProtocol:@protocol(AIBudsDeviceWorkModeAPI)]) {
    NSLog(@"Device does not support work modes");
    return;
}

switch (device.workMode) {
    case AIBudsWorkModeNormal:
        NSLog(@"Normal mode");
        break;
    case AIBudsWorkModeGame:
        NSLog(@"Game mode");
        break;
    default:
        NSLog(@"Unknown work mode");
        break;
}
```

## Error Handling

There is no asynchronous error result. Handle missing protocol conformance and unknown enum values.

## Best Practices

1. **Read the Property Directly**: Do not create an asynchronous get-work-mode wrapper.
2. **Handle Unknown Values**: Include an unknown/default branch for forward compatibility.
3. **Observe Device Updates**: Refresh UI when the SDK reports a work-mode change through the device delegate.

## Notes

- The public SDK currently defines `normal` and `game` work modes.
- Changing the mode uses `setWorkMode(_:completion:)`; it is separate from this read-only property.
