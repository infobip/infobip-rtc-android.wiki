- [`static CallOptions.Builder builder()`](#builder)
- [`boolean isVideo()`](#is-video)
- [`RecordingOptions getRecordingOptions()`](#get-recording-options)
- [`VideoOptions getVideoOptions()`](#get-video-options)
- [`Map<String, String> getCustomData()`](#get-custom-data)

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
<a name="is-video"></a>

## `isVideo()`

### Description

Getter for `video` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - value of `video` field.

### Example

```java
boolean video = CallOptions.builder().video(true).build().isVideo();
```

\
\
<a name="get-recording-options"></a>

## `getRecordingOptions()`

### Description

Getter for `recordingOptions` field.

### Arguments

- `none`

### Returns

- [`RecordingOptions`](./RecordingOptions) - value of `recordingOptions` field.

### Example

```java
RecordingOptions recordingOptions = RecordingOptions.builder()
                            .audio(true)
                            .video(true)
                            .build();

RecordingOptions recordingOptions = CallOptions.builder().recordingOptions(recordingOptions).build().getRecordingOptions();
```

\
\
<a name="get-video-options"></a>

## `getVideoOptions()`

### Description

Getter for `videoOptions` field.

### Arguments

- `none`

### Returns

- [`VideoOptions`](./VideoOptions) - value of `videoOptions` field.

### Example

```java
VideoOptions videoOptions = VideoOptions.builder()
                            .cameraOrientation(VideoOptions.CameraOrientation.FRONT)
                            .build();

VideoOptions videoOptions = CallOptions.builder().videoOptions(videoOptions).build().getVideoOptions();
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
  representing the additional custom information added to the call options

### Example

```java
CallOptions callOptions = CallOptions.builder().customData(Map.of("userId", "bgxy-as45-ddf3")).build();
Map<String, String> customData = callOptions.getCustomData();
```
