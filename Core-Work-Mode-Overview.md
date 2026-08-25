# Work Mode Overview

Welcome to the Work Mode documentation for the AIBuds SDK. This section covers APIs for managing the device's operational mode, such as normal mode and game mode.

## Available Features

> Browse the generated Wiki navigation for the pages in this section.

## Getting Started

To work with work modes, follow these steps:

1. **Connect to Device** - Establish a connection with your AIBuds device
2. **Check Protocol Conformance** - Verify the device conforms to `DeviceWorkModeAPI` protocol
3. **Get Current Mode** - Read the `workMode` property
4. **Set Mode** - Call `setWorkMode(_:completion:)` with a `WorkMode` value

## Key Concepts

### Work Modes

[`WorkMode`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/7f3153422b85c5d1) defines the following values:

> The interactive work mode reference is available in the [full documentation](https://docs-aibuds.github.io/docs/core/work-mode/overview).

### Protocol Reference

Work mode functionality is accessed through the `DeviceWorkModeAPI` protocol:

  ### Swift

    ```swift
    guard let device = device as? DeviceWorkModeAPI else {
        print("Device does not support DeviceWorkModeAPI")
        return
    }
    ```
  
  ### Objective-C

    ```objc
    id<AIBudsDeviceWorkModeAPI> device = (id<AIBudsDeviceWorkModeAPI>)self.device;
    if (![device conformsToProtocol:@protocol(AIBudsDeviceWorkModeAPI)]) {
        NSLog(@"Device does not support AIBudsDeviceWorkModeAPI");
        return;
    }
    ```
  

## Best Practices

1. **Check Protocol Conformance**: Always verify the device supports the `DeviceWorkModeAPI` protocol
2. **Handle Mode Changes**: Implement `device(_:didWorkModeChanged:)` when the device delegate should receive updates
3. **Provide Feedback**: Inform users when the mode is successfully changed
4. **Respect User Intent**: Change work mode only in response to an appropriate application or user action

## Notes

- Not all devices support multiple work modes
- Available modes depend on device capabilities
- The public API does not define device-specific audio or latency effects for a mode
