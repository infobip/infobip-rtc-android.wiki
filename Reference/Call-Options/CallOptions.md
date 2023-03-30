- [`static CallOptions.Builder builder()`](#builder)
- [`boolean isAudio()`](#is-audio)
- [`AudioOptions getAudioOptions()`](#get-audio-options)
- [`RecordingOptions getRecordingOptions()`](#get-recording-options)

\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates builder instance used to build a new instance of `CallOptions`.

### Arguments

- `none`

### Returns

- [`CallOptions.Builder`](./CallOptions) - instance of builder.

### Example

```java
CallOptions.Builder builder = CallOptions.builder();
CallOptions callOptions = builder.build();
```

\
\
<a name="is-audio"></a>

## `boolean isAudio()`

### Description

Getter for `audio` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - value of `audio` field.

### Example

```java
boolean audio = CallOptions.builder().audio(true).build().isAudio();
```

\
\
<a name="get-audio-options"></a>

## `AudioOptions getAudioOptions()`

### Description

Getter for `audioOptions` field.

### Arguments

- `none`

### Returns

- [`AudioOptions`](./AudioOptions) - value of `audioOptions` field.

### Example

```java
CallOptions callOptions = CallOptions.builder()
        .audioOption(AudioOptions.builder().build())
        .build();
AudioOptions audioOptions = callOptions.getAudioOptions();
```

\
\
<a name="get-recording-options"></a>

## `RecordingOptions getRecordingOptions()`

### Description

Getter for `recordingOptions` field.

### Arguments

- `none`

### Returns

- [`RecordingOptions`](./RecordingOptions) - value of `recordingOptions` field.

### Example

```java
CallOptions callOptions = CallOptions.builder()
        .recordingOptions(RecordingOptions.builder().recordingType(RecordingType.AUDIO_AND_VIDEO).build())
        .build();
RecordingOptions recordingOptions = callOptions.getRecordingOptions();
```
