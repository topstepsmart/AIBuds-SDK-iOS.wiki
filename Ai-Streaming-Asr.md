# Streaming ASR

Send audio data or a local audio file to the selected AI provider and receive incremental speech-recognition results.

## Prerequisites

- `AIBudsAISDK` is initialized and a registered provider is selected.
- The provider supports [`StreamingASRServiceAPI`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/64941e2abc1a94b4).
- The input bytes match the `audioFormat` specified by the configuration.
- `languageForSpeechInput`, when supplied, uses a hyphenated language identifier such as `en-US` or `zh-CN`.

## API Reference

### Framework

`AIBudsAI.xcframework`

### Import

### Swift

```swift
import AIBudsAI
import AIBudsAIFoundation
```

### Objective-C

```objectivec
#import <AIBudsAI/AIBudsAI-Swift.h>
```

### Declaration

### Swift

```swift
/// Recognizes voice data.
/// - Parameters:
///   - data: The audio data to recognize.
///   - config: The recognition configuration.
///   - onTranscript: Called for each incremental transcript result.
///   - onFailed: Called when recognition fails.
///   - onFinish: Called when recognition finishes.
public static func recognizeVoice(_ data: Data,
                                  config: StreamingASRConfig = .default,
                            onTranscript: ((_ transcriptData: StreamSpeechASRModel) -> Void)? = nil,
                                onFailed: ((_ error: NSError) -> Void)? = nil,
                                onFinish: (() -> Void)? = nil) -> Void

/// Recognizes a voice file.
/// - Parameters:
///   - filePath: The local path of the audio file to recognize.
///   - config: The recognition configuration.
///   - onTranscript: Called for each incremental transcript result.
///   - onFailed: Called when recognition fails.
///   - onFinish: Called when recognition finishes.
public static func recognizeVoice(withFile filePath: String,
                                             config: StreamingASRConfig = .default,
                                       onTranscript: ((_ transcriptData: StreamSpeechASRModel) -> Void)? = nil,
                                           onFailed: ((_ error: NSError) -> Void)? = nil,
                                           onFinish: (() -> Void)? = nil) -> Void
```

### Objective-C

```objectivec
/// Recognizes voice data.
/// - Parameters:
///   - data: The audio data to recognize.
///   - config: The recognition configuration.
///   - onTranscript: Called for each incremental transcript result.
///   - onFailed: Called when recognition fails.
///   - onFinish: Called when recognition finishes.
+ (void)recognizeVoiceData:(NSData * _Nonnull)data
                withConfig:(AIBudsStreamingASRConfig * _Nonnull)config
              onTranscript:(void (^ _Nullable)(AIBudsStreamSpeechASRModel * _Nonnull))onTranscript
                  onFailed:(void (^ _Nullable)(NSError * _Nonnull))onFailed
                  onFinish:(void (^ _Nullable)(void))onFinish;

/// Recognizes a voice file.
/// - Parameters:
///   - filePath: The local path of the audio file to recognize.
///   - config: The recognition configuration.
///   - onTranscript: Called for each incremental transcript result.
///   - onFailed: Called when recognition fails.
///   - onFinish: Called when recognition finishes.
+ (void)recognizeVoiceFile:(NSString * _Nonnull)filePath
                withConfig:(AIBudsStreamingASRConfig * _Nonnull)config
              onTranscript:(void (^ _Nullable)(AIBudsStreamSpeechASRModel * _Nonnull))onTranscript
                  onFailed:(void (^ _Nullable)(NSError * _Nonnull))onFailed
                  onFinish:(void (^ _Nullable)(void))onFinish;
```

Both overloads are exposed by `AIBudsAISDK` and route to the selected provider's [`StreamingASRServiceAPI`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/64941e2abc1a94b4) implementation.

### Configuration

Create [`StreamingASRConfig`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/fc3826324c1486ab) with:

| Value | Description |
| --- | --- |
| `languageForSpeechInput` | Optional recognition language. When omitted, the provider uses the current app localization language. |
| `audioFormat` | Input format, such as `.pcm`, `.mp3`, or `.wav`. |
| `enableSpeakerDiarization` | Whether the provider should identify speaker segments. Defaults to `false`. |

The input format uses [`AIAudioFormat`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/a6d29e86ae83dfec):

| Value | Input |
| --- | --- |
| `.pcm` | Raw PCM audio matching the selected provider's required sample format. |
| `.opus` | Opus-encoded audio. |
| `.mp3` | MP3 audio. |
| `.wav` | WAV container audio. |
| `.none` / `.unknown` | No usable format; do not start recognition with these values. |

Each [`StreamSpeechASRModel`](https://docs-aibuds.github.io/api-reference/aibuds-sdk#/symbol/b8b836993c5b5d49) includes a sequence, optional request ID, incremental transcript, definiteness flag, optional transcript sequence, and optional speaker segments.

## Usage Examples

### Recognize a File

### Swift

```swift
let config = StreamingASRConfig(
    languageForSpeechInput: "en-US",
    audioFormat: .wav,
    enableSpeakerDiarization: true
)

AIBudsAISDK.recognizeVoice(
    withFile: fileURL.path,
    config: config,
    onTranscript: { result in
        print("Sequence \(result.sequence): \(result.transcript ?? "")")
        if result.isDefinite {
            print("Definite transcript received")
        }
    },
    onFailed: { error in
        print("Recognition failed: \(error.localizedDescription)")
    },
    onFinish: {
        print("Recognition finished")
    }
)
```

### Objective-C

```objectivec
AIBudsStreamingASRConfig *config =
    [[AIBudsStreamingASRConfig alloc] initWithLanguageForSpeechInput:@"en-US"
                                                         audioFormat:AIBudsAIAudioFormatWav
                                            enableSpeakerDiarization:YES];

[AIBudsAISDK recognizeVoiceFile:fileURL.path
    withConfig:config
    onTranscript:^(AIBudsStreamSpeechASRModel *result) {
        NSLog(@"Sequence %ld: %@", (long)result.sequence, result.transcript ?: @"");
        if (result.isDefinite) {
            NSLog(@"Definite transcript received");
        }
    }
    onFailed:^(NSError *error) {
        NSLog(@"Recognition failed: %@", error.localizedDescription);
    }
    onFinish:^{
        NSLog(@"Recognition finished");
    }];
```

For in-memory audio, call `recognizeVoice(_:config:onTranscript:onFailed:onFinish:)` with `Data` / `NSData` and the same callback handling.

## Notes

- Transcript text is incremental and may repeat as a sentence becomes more complete; use `sequence`, `transcriptSequence`, and `isDefinite` when assembling UI output.
- The current API accepts a complete `Data` value or file path. It does not expose start/append/stop streaming controls or a recognition delegate.
- `onFinish` has no result value. Store the latest transcript received by `onTranscript` if the final text is needed after completion.
- Supported formats, languages, and speaker diarization behavior can vary by provider.
