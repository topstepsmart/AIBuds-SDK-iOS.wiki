# JPEG Image Live Streaming

Start the device's JPEG live-stream mode and render each complete JPEG image delivered by the SDK.

## Prerequisites

- The device is connected and ready and conforms to [`LiveStreamingAPI`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/b8981319a9c4575c).
- `supportsJPEGImageLiveStreaming` is `true`.
- Your UI can decode and replace images without blocking the data callback.

## API Reference

### Framework

`AIBuds.xcframework`

### Import

### Swift

```swift
import AIBuds
import UIKit
```

### Objective-C

```objectivec
#import <AIBuds/AIBuds-Swift.h>
#import <AIBuds/AIBuds.h>
#import <UIKit/UIKit.h>
```

### Properties

### Swift

```swift
/// Whether JPEG image live streaming is supported
var supportsJPEGImageLiveStreaming: Bool { get }
```

### Objective-C

```objectivec
/// Whether JPEG image live streaming is supported.
@property(nonatomic, readonly) BOOL supportsJPEGImageLiveStreaming;
```

### Instance Method

### Swift

```swift
/// Start JPEG image live streaming
/// - Parameters:
///   - sessionStartCompletionHandler: Session start completion handler
///   - jpegDataReceivedHandler: JPEG data received handler
///   - sessionFinishHandler: Session finish handler
func startJPEGImageLiveStreaming(
    withSessionStartCompletionHandler sessionStartCompletionHandler:
        AIBudsLiveStreamingSessionStartCompletionHandler?,
    jpegDataReceivedHandler: AIBudsLiveStreamingJpegDataReceivedHandler?,
    sessionFinishHandler: AIBudsLiveStreamingSessionFinishHandler?
)
```

### Objective-C

```objectivec
/// Start JPEG image live streaming
/// - Parameters:
///   - sessionStartCompletionHandler: Session start completion handler
///   - jpegDataReceivedHandler: JPEG data received handler
///   - sessionFinishHandler: Session finish handler
- (void)
    startJPEGImageLiveStreamingWithSessionStartCompletionHandler:
        (AIBudsLiveStreamingSessionStartCompletionHandler _Nullable)sessionStartCompletionHandler
                                         jpegDataReceivedHandler:
                                             (AIBudsLiveStreamingJpegDataReceivedHandler _Nullable)
                                                 jpegDataReceivedHandler
                                            sessionFinishHandler:
                                                (AIBudsLiveStreamingSessionFinishHandler _Nullable)
                                                    sessionFinishHandler;
```

See [`startJPEGImageLiveStreaming`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/1a5211c9101574cd).

### Callback Values

| Handler | Values | Meaning |
| --- | --- | --- |
| `sessionStartCompletionHandler` | `success`, `error` | Reports whether the live-stream session started. |
| `jpegDataReceivedHandler` | `jpegData` | Delivers one complete JPEG image as `Data` / `NSData`. |
| `sessionFinishHandler` | `isUserInitiatedStop`, `error` | Reports the terminal session outcome and whether the stop was user initiated. |

### Return Value

The method does not return a value directly. Media and lifecycle results are delivered through the handlers.

## Usage Examples

### Swift

```swift
guard let streamingDevice = device as? LiveStreamingAPI,
    streamingDevice.supportsJPEGImageLiveStreaming
else { return }

streamingDevice.startJPEGImageLiveStreaming(
    withSessionStartCompletionHandler: { success, error in
        DispatchQueue.main.async {
            self.setStreamingActive(success)
            if let error { self.show(error) }
        }
    },
    jpegDataReceivedHandler: { jpegData in
        // Decode away from the UI update, then assign the image on the main queue.
        guard let image = UIImage(data: jpegData) else { return }
        DispatchQueue.main.async {
            self.imageView.image = image
        }
    },
    sessionFinishHandler: { userStopped, error in
        DispatchQueue.main.async {
            self.setStreamingActive(false)
            self.handleFinish(userStopped: userStopped, error: error)
        }
    }
)
```

### Objective-C

```objectivec
id<AIBudsLiveStreamingAPI> streamingDevice = (id<AIBudsLiveStreamingAPI>)self.device;
if (![streamingDevice conformsToProtocol:@protocol(AIBudsLiveStreamingAPI)] ||
    !streamingDevice.supportsJPEGImageLiveStreaming) {
    return;
}

__weak typeof(self) weakSelf = self;
[streamingDevice
    startJPEGImageLiveStreamingWithSessionStartCompletionHandler:^(BOOL success, NSError *error) {
        dispatch_async(dispatch_get_main_queue(), ^{
            [weakSelf setStreamingActive:success];
            if (error)
                [weakSelf showError:error];
        });
    }
    jpegDataReceivedHandler:^(NSData *jpegData) {
        UIImage *image = [UIImage imageWithData:jpegData];
        if (!image)
            return;
        dispatch_async(dispatch_get_main_queue(), ^{
            weakSelf.imageView.image = image;
        });
    }
    sessionFinishHandler:^(BOOL userStopped, NSError *error) {
        dispatch_async(dispatch_get_main_queue(), ^{
            [weakSelf setStreamingActive:NO];
            [weakSelf handleFinishUserStopped:userStopped error:error];
        });
    }];
```

## Error Handling

- Reject invalid JPEG data without replacing the last valid image.
- Treat `sessionStartCompletionHandler` failure as a failed session start.
- In `sessionFinishHandler`, distinguish a user stop from an interruption and use `error` when present.
- Do not infer frame loss, frame rate, or ordering guarantees beyond the callback sequence provided by the SDK.

## Best Practices

1. Avoid retaining every JPEG frame; replace the displayed image or use a bounded buffer.
2. Keep image decoding and UI assignment lightweight to avoid callback backlog.
3. Clear frame counters and presentation state when a new session begins.
4. Call `stopLiveStreaming()` when leaving the feature instead of only hiding the image view.

## Notes

- The public SDK does not specify a fixed JPEG resolution or frame rate.
- JPEG mode does not require `AIBudsLiveStream` playback classes.
- `jpegDataReceivedHandler` provides compressed JPEG data, not raw pixel buffers.
