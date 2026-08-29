# View Camera Firmware Version

Read the optional camera firmware version from a connected device.

## Prerequisites

- The device is connected and ready.
- The device conforms to [`DeviceCameraAPI`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/c6f5520d9671e97c).

## API Reference

### Framework

`AIBuds.xcframework`

### Import

### Swift

```swift
import AIBuds
```

### Objective-C

```objectivec
#import <AIBuds/AIBuds-Swift.h>
#import <AIBuds/AIBuds.h>
```

### Protocol Property

### Swift

```swift
/// The protocol for device API that supports camera.
protocol DeviceCameraAPI: DeviceAPI {
    /// Camera firmware version string, may be nil if unavailable.
    var cameraFirmwareVersion: String? { get }
}
```

### Objective-C

```objectivec
/// The protocol for device API that supports camera.
@protocol AIBudsDeviceCameraAPI <AIBudsDeviceAPI>
/// Camera firmware version string, may be nil if unavailable.
@property(nonatomic, readonly, copy) NSString *_Nullable cameraFirmwareVersion;
@end
```

See [`cameraFirmwareVersion`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/261205e3ce67177d) in the API Reference.

## Usage Examples

### Swift

```swift
guard let device = device as? DeviceCameraAPI else {
    print("Device does not support camera APIs")
    return
}

print(device.cameraFirmwareVersion ?? "Camera firmware version unavailable")
```

### Objective-C

```objectivec
id<AIBudsDeviceCameraAPI> device = (id<AIBudsDeviceCameraAPI>)self.device;
if ([device conformsToProtocol:@protocol(AIBudsDeviceCameraAPI)]) {
    NSLog(@"%@", device.cameraFirmwareVersion ?: @"Camera firmware version unavailable");
}
```

`nil` means the value is unavailable; it is not an operation failure requiring a retry.
