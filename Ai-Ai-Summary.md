# AI Summary

Generate a concise summary from text and update the UI as the selected provider returns incremental results.

## Prerequisites

- `AIBudsAISDK` is initialized and a registered provider is selected.
- The provider supports [`AISummaryServiceAPI`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/83e2e3354f372d77).
- Provider authentication and network access are available when required.
- The input text is non-empty.

## API Reference

### Framework

`AIBudsAI.xcframework`

### Import

### Swift

```swift
import AIBudsAI
```

### Objective-C

```objectivec
#import <AIBudsAI/AIBudsAI-Swift.h>
```

### Declaration

### Swift

```swift
/// Generates a concise summary for the provided text.
/// - Parameters:
///   - text: The text to summarize.
///   - streamResultHandler: Called repeatedly with the current summary.
///     - isFinal: `true` when the summary is complete; otherwise `false`.
///     - transcript: The current incremental summary text.
///     - error: The operation error, or `nil` when no error occurred.
public static func summary(withText text: String,
                     streamResultHandler: ((_ isFinal: Bool, _ transcript: String?, _ error: Error?) -> Void)? = nil)

/// Streams the summary and any mind map from the provider.
public static func summary(
    withText text: String,
    options: AISummaryOptions,
    streamResultHandler: @escaping (AISummaryResult?, Error?) -> Void
)

/// Cancels the current summary operation before it completes.
public static func cancelSummary()
```

### Objective-C

```objectivec
/// Generates a concise summary for the provided text.
/// - Parameters:
///   - text: The text to summarize.
///   - streamResultHandler: Called repeatedly with the current summary.
///     - isFinal: `YES` when the summary is complete; otherwise `NO`.
///     - transcript: The current incremental summary text.
///     - error: The operation error, or `nil` when no error occurred.
+ (void)summaryWithText:(NSString * _Nonnull)text
    streamResultHandler:(void (^ _Nullable)(BOOL, NSString * _Nullable, NSError * _Nullable))streamResultHandler;

/// Streams the summary and any mind map from the provider.
+ (void) summaryWithText:(NSString * _Nonnull)text
                 options:(AIBudsAISummaryOptions * _Nonnull)options
     streamResultHandler:(void (^ _Nonnull)(AIBudsAISummaryResult * _Nullable, NSError * _Nullable))streamResultHandler;

/// Cancels the current summary operation before it completes.
+ (void)cancelSummary;
```

See the options, result model, and cancellation method. [`AISummaryOptions`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/65e5303bb03ccbe1) · [`AISummaryResult`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/83a2cb5593c9ac0a) · [`cancelSummary`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/b6cc4d0ac190c87a)

## Usage Examples

### Swift

```swift
let sourceText = """
    The AIBuds SDK connects supported devices to an iOS application and exposes
    device control, media, AI, voice assistant, and diagnostic capabilities.
    """

AIBudsAISDK.summary(withText: sourceText) { isFinal, transcript, error in
    DispatchQueue.main.async {
        if let error {
            summaryLabel.text = "Summary failed: \(error.localizedDescription)"
            return
        }

        if let transcript {
            summaryLabel.text = transcript
        }

        if isFinal {
            summaryActivityIndicator.stopAnimating()
        }
    }
}
```

### Objective-C

```objectivec
NSString *sourceText = @"The AIBuds SDK connects supported devices to an iOS application and "
                        "exposes device control, media, AI, voice assistant, and diagnostic "
                        "capabilities.";

[AIBudsAISDK summaryWithText:sourceText
         streamResultHandler:^(BOOL isFinal, NSString *transcript, NSError *error) {
             dispatch_async(dispatch_get_main_queue(), ^{
                 if (error != nil) {
                     self.summaryLabel.text = [NSString
                         stringWithFormat:@"Summary failed: %@", error.localizedDescription];
                     return;
                 }

                 if (transcript != nil) {
                     self.summaryLabel.text = transcript;
                 }

                 if (isFinal) {
                     [self.summaryActivityIndicator stopAnimating];
                 }
             });
         }];
```

Cancel an in-progress request when its result is no longer needed:

### Swift

```swift
AIBudsAISDK.cancelSummary()
```

### Objective-C

```objectivec
[AIBudsAISDK cancelSummary];
```

## Include a Mind Map

If the service supports mind maps, the final callback can include the complete HTML in `mindMapHTML`. Earlier callbacks contain only summary text. Treat the HTML as untrusted content.

Set `requiresMindMap` if your app needs a mind map. If the service only supports text, the SDK returns an error before submitting the request. If the service completes the summary without a required map, the callback may return both the summary text and an error.

## Notes

- Pass the text to summarize directly. The API accepts neither a file path nor a `maxLength` parameter.
- Each transcript can replace the previous displayed value because the provider returns an incrementally growing summary.
- Treat a non-`nil` error as failure even if a transcript was received earlier.
- `cancelSummary()` does not provide a completion callback; update application state when cancellation is requested.
