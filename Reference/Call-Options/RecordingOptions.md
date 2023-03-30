- [`static RecordingOptions.Builder builder()`](#builder)
- [`RecordingType getRecordingType()`](#get-recording-type)

\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates builder instance used to build a new instance of `RecordingOptions`.

### Arguments

- `none`

### Returns

- [`RecordingOptions.Builder`](./RecordingOptions) - instance of builder.

### Example

```java
RecordingOptions.Builder builder = RecordingOptions.builder();
RecordingOptions recordingOptions = builder.build();
```

\
\
<a name="get-recording-type"></a>

## `getRecordingType()`

### Description

Getter for `recordingType` field.

### Arguments

- `none`

### Returns

- [`RecordingType`](./RecordingType) - value of `recordingType` field.

### Example

```java
RecordingOptions recordingOptions = RecordingOptions.builder()
        .cameraOrientation(RecordingType.AUDIO_AND_VIDEO)
        .build();
RecordingType recordingType = recordingOptions.getRecordingType();
```
