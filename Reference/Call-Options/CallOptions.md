- [`boolean isAudio()`](#is-audio)
- [`AudioOptions getAudioOptions()`](#get-audio-options)
- [`RecordingOptions getRecordingOptions()`](#get-recording-options)
- [`Map<String, String> getCustomData()`](#get-custom-data)
- [`boolean isAutoReconnect()`](#is-auto-reconnect)
- [`PlatformOptions getPlatformOptions()`](#get-platform-options)

\
\
<a name="is-audio"></a>

## `isAudio()`

### Description

Getter for the `audio` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - The value of the `audio` field indicating
  whether the call should include local audio.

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

- [`AudioOptions`](./AudioOptions) - The value of the `audioOptions` field indicating what configuration should be used
  for the audio.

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

- [`RecordingOptions`](./RecordingOptions) - The value of the `recordingOptions` field representing the recording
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

Getter for the `customData` field.

### Arguments

- `none`

### Returns

- [`Map<String, String>`](https://developer.android.com/reference/java/util/Map) - The value of the `customData` field
  representing the additional custom information added to the call options.

### Example

```java
PhoneCallOptions phoneCallOptions = PhoneCallOptions.builder()
        .customData(Map.of("username", "Alice"))
        .build();
Map<String, String> customData = phoneCallOptions.getCustomData();
```

\
\
<a name="is-auto-reconnect"></a>

## `isAutoReconnect()`

### Description

Getter for the `autoReconnect` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - The value of the `autoReconnect` field
  indicating whether the call should automatically reconnect.

### Example

```java
PhoneCallOptions phoneCallOptions = PhoneCallOptions.builder()
        .autoReconnect(true)
        .build();
boolean autoReconnectEnabled = phoneCallOptions.isAutoReconnect();
```

\
\
<a name="get-platform-options"></a>

## `getPlatformOptions()`

### Description

Getter for the `platformOptions` field.

### Arguments

- `none`

### Returns

- [`PlatformOptions`](./PlatformOptions) - The value of the `platformOptions` field containing
  platform metadata such as `applicationId` and `entityId`. For more details, see
  [documentation](https://www.infobip.com/docs/cpaas-x/application-and-entity-management).
  Defaults to `PlatformOptions.builder().build()`.

### Example

```java
PhoneCallOptions phoneCallOptions = PhoneCallOptions.builder()
        .platformOptions(PlatformOptions.builder().applicationId("my-app-id").build())
        .build();
PlatformOptions platformOptions = phoneCallOptions.getPlatformOptions();
```
