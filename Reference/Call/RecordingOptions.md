- [`static RecordingOptions.Builder builder()`](#builder)
- [`boolean isAudio()`](#is-audio)
- [`boolean isVideo()`](#is-video)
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
RecordingOptions recordingOptions = builder.audio(true).video(true).build(); // Both audio and video stream will be recorded.
```

\
\
<a name="is-audio"></a>

## `isAudio()`

### Description

Returns true if audio stream is going to be or is being recorded, else false.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - true if audio stream is recorded, else false.

### Example

```java
Call call = InfobipRTC.getActiveCall();
RecordingOptions recordingOptions = call.getRecordingOptions();
Log.d("WebRTC", String.format("Audio stream is being recorded: %s", recordingOptions.isAudio()));
```

\
\
<a name="is-video"></a>

## `isVideo()`

### Description

Returns true if video stream is going to be or is being recorded, else false.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - true if video stream is recorded, else false.

### Example

```java
Call call = InfobipRTC.getActiveCall();
RecordingOptions recordingOptions = call.getRecordingOptions();
Log.d("WebRTC", String.format("Video stream is being recorded: %s", recordingOptions.isVideo()));
```
