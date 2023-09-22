- [`boolean isAudio()`](#is-audio)
- [`AudioOptions getAudioOptions()`](#get-audio-options)
- [`RecordingOptions getRecordingOptions()`](#get-recording-options)
- [`Map<String, String> getCustomData()`](#get-custom-data)

\
\
<a name="is-audio"></a>

## `isAudio()`

### Description

Getter for the `audio` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Value of the `audio` field indicating whether
  the call should include local audio.

### Example

```java
PhoneCallOptions phoneCallOptions = PhoneCallOptions.builder().audio(false).build();
boolean audio = phoneCallOptions.isAudio();
```

\
\
<a name="get-audio-options"></a>

## `getAudioOptions()`

### Description

Getter for the `audioOptions` field.

### Arguments

- `none`

### Returns

- [`AudioOptions`](./AudioOptions) - Value of the `audioOptions` field indicating what configuration should be used for
  the audio.

### Example

```java
PhoneCallOptions phoneCallOptions = PhoneCallOptions.builder()
        .audioOptions(AudioOptions.builder().lowDataMode(true).build())
        .build();
AudioOptions audioOptions = phoneCallOptions.getAudioOptions();
```

\
\
<a name="get-recording-options"></a>

## `getRecordingOptions()`

### Description

Getter for the `recordingOptions` field.

### Arguments

- `none`

### Returns

- [`RecordingOptions`](./RecordingOptions) - Value of the `recordingOptions` field representing the recording
  configuration to be used for the call.

### Example

```java
PhoneCallOptions phoneCallOptions = PhoneCallOptions.builder()
        .recordingOptions(RecordingOptions.builder().recordingType(RecordingType.AUDIO).build())
        .build();
RecordingOptions recordingOptions = phoneCallOptions.getRecordingOptions();
```

\
\
<a name="get-custom-data"></a>

## `getCustomData()`

### Description

Getter for `customData` field.

### Arguments

- `none`

### Returns

- [`Map<String, String>`](https://developer.android.com/reference/java/util/Map) - Value of the `customData` field
  representing the additional custom information added to the call options.

### Example

```java
CallOptions callOptions = CallOptions.builder().customData(Map.of("username", "Alice")).build();
Map<String, String> customData = callOptions.getCustomData();
```
