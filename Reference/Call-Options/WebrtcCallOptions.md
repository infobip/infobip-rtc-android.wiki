# `extends` [`CallOptions`](./CallOptions)

- [`static WebrtcCallOptions.Builder builder()`](#builder)
- [`boolean isVideo()`](#is-video)
- [`VideoOptions getVideoOptions()`](#get-video-options)
- [`boolean isDataChannel()`](#is-data-channel)
- [`static class Builder`](#builder-class)

\
\
<a name="builder"></a>

## `builder()`

### Description

Creates a builder instance used to build a new instance of `WebrtcCallOptions`.

### Arguments

- `none`

### Returns

- [`WebrtcCallOptions.Builder`](./WebrtcCallOptions#builder-class) - Instance of the builder.

### Example

```java
WebrtcCallOptions.Builder webrtcCallOptionsBuilder = WebrtcCallOptions.builder();
```

\
\
<a name="is-video"></a>

## `isVideo()`

### Description

Getter for the `video` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - The value of the `video` field indicating
  whether the call should include local video.

### Example

```java
WebrtcCallOptions webrtcCallOptions = WebrtcCallOptions.builder().video(true).build();
boolean video = webrtcCallOptions.isVideo();
```

\
\
<a name="get-video-options"></a>

## `getVideoOptions()`

### Description

Getter for the `videoOptions` field.

### Arguments

- `none`

### Returns

- [`VideoOptions`](./VideoOptions) - The value of the `videoOptions` field indicating what configuration should be used
  for the local video.

### Example

```java
WebrtcCallOptions webrtcCallOptions = WebrtcCallOptions.builder()
        .videoOptions(VideoOptions.builder().cameraOrientation(VideoOptions.CameraOrientation.BACK).build())
        .build();
VideoOptions videoOptions = webrtcCallOptions.getVideoOptions();
```

\
\
<a name="is-data-channel"></a>

## `isDataChannel()`

### Description

Getter for the `dataChannel` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - The value of the `dataChannel` field
  indicating whether the data channel should be created for this call.

### Example

```java
WebrtcCallOptions webrtcCallOptions = WebrtcCallOptions.builder().dataChannel(true).build();
boolean dataChannel = webrtcCallOptions.isDataChannel();
```

\
\
<a name="builder-class"></a>

## `Builder`

- [`Builder audio(boolean audio)`](#builder-audio)
- [`Builder video(boolean video)`](#builder-video)
- [`Builder audioOptions(AudioOptions audioOptions)`](#builder-audio-options)
- [`Builder videoOptions(VideoOptions videoOptions)`](#builder-video-options)
- [`Builder recordingOptions(RecordingOptions recordingOptions)`](#builder-recording-options)
- [`Builder customData(Map<String, String> customData)`](#builder-custom-data)
- [`Builder dataChannel(boolean dataChannel)`](#builder-data-channel)
- [`Builder autoReconnect(boolean autoReconnect)`](#builder-auto-reconnect)
- [`Builder platformOptions(PlatformOptions platformOptions)`](#builder-platform-options)
- [`WebrtcCallOptions build()`](#builder-build)

------------------------------------------------------------------------------------------------------------------------

\
\
<a name="builder-audio"></a>

## `audio(audio)`

### Description

Setter for the `audio` field.

### Arguments

- `audio`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the local audio should be
  enabled. Enabled by default.

### Returns

- [`WebrtcCallOptions.Builder`](./WebrtcCallOptions#builder-class) - Instance of the builder.

### Example

```java
WebrtcCallOptions.Builder webrtcCallOptionsBuilder = WebrtcCallOptions.builder().audio(false);
```

\
\
<a name="builder-video"></a>

## `video(video)`

Setter for the `video` field.

### Arguments

- `video`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the video should be
  enabled. Disabled by default.

### Returns

- [`WebrtcCallOptions.Builder`](./WebrtcCallOptions#builder-class) - Instance of the builder.

### Example

```java
WebrtcCallOptions.Builder webrtcCallOptionsBuilder = WebrtcCallOptions.builder().video(true);
```

\
\
<a name="builder-audio-options"></a>

## `audioOptions(audioOptions)`

### Description

Setter for the `audioOptions` field.

### Arguments

- `audioOptions`: [`AudioOptions`](./AudioOptions) - Configuration used for the audio in the call.

### Returns

- [`WebrtcCallOptions.Builder`](./WebrtcCallOptions#builder-class) - Instance of the builder.

### Example

```java
AudioOptions audioOptions = AudioOptions.builder().lowDataMode(true).build();
WebrtcCallOptions.Builder webrtcCallOptionsBuilder = WebrtcCallOptions.builder().audioOptions(audioOptions);
```

\
\
<a name="builder-video-options"></a>

## `videoOptions(videoOptions)`

### Description

Setter for the `videoOptions` field.

### Arguments

- `videoOptions`: [`VideoOptions`](./VideoOptions) - Configuration used for the local video in the call.

### Returns

- [`WebrtcCallOptions.Builder`](./WebrtcCallOptions#builder-class) - Instance of the builder.

### Example

```java
VideoOptions videoOptions = VideoOptions.builder().cameraOrientation(VideoOptions.CameraOrientation.BACK).build();
WebrtcCallOptions.Builder webrtcCallOptionsBuilder = WebrtcCallOptions.builder().videoOptions(videoOptions);
```

\
\
<a name="builder-recording-options"></a>

## `recordingOptions(recordingOptions)`

### Description

Setter for the `recordingOptions` field.

### Arguments

- `recordingOptions`: [`RecordingOptions`](./RecordingOptions) - Recording configuration to be used for the call.

### Returns

- [`WebrtcCallOptions.Builder`](./WebrtcCallOptions#builder-class) - Instance of the builder.

### Example

```java
RecordingOptions recordingOptions = RecordingOptions.Builder.recordingType(RecordingType.AUDIO_AND_VIDEO).build();
WebrtcCallOptions.Builder webrtcCallOptionsBuilder = WebrtcCallOptions.builder().recordingOptions(recordingOptions);
```

\
\
<a name="builder-custom-data"></a>

## `customData(customData)`

### Description

Setter for the `customData` field.

### Arguments

- `customData`: [`Map<String, String>`](https://developer.android.com/reference/java/util/Map) - Object containing
  custom additional information. Empty by default. This object will be forwarded to the other peer in the incoming call
  event.

### Returns

- [`WebrtcCallOptions.Builder`](./WebrtcCallOptions#builder-class) - Instance of the builder.

### Example

```java
Map<String, String> customData = Map.of("username", "Alice");
WebrtcCallOptions.Builder webrtcCallOptionsBuilder = WebrtcCallOptions.builder().customData(customData);
```

\
\
<a name="builder-data-channel"></a>

## `dataChannel(dataChannel)`

### Description

Setter for the `dataChannel` field.

### Arguments

- `dataChannel`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the data channel
  should be enabled. Disabled by default.

### Returns

- [`WebrtcCallOptions.Builder`](./WebrtcCallOptions#builder-class) - Instance of the builder.

### Example

```java
WebrtcCallOptions.Builder webrtcCallOptionsBuilder = WebrtcCallOptions.builder().dataChannel(true);
```

\
\
<a name="builder-auto-reconnect"></a>

## `autoReconnect(autoReconnect)`

### Description

Setter for the `autoReconnect` field.

### Arguments

- `autoReconnect`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the automatic call
  reconnect should be enabled. Disabled by default.

### Returns

- [`WebrtcCallOptions.Builder`](./WebrtcCallOptions#builder-class) - Instance of the builder.

### Example

```java
WebrtcCallOptions.Builder webrtcCallOptionsBuilder = WebrtcCallOptions.builder().autoReconnect(true);
```

\
\
<a name="builder-platform-options"></a>

## `platformOptions(platformOptions)`

### Description

Setter for the `platformOptions` field.

### Arguments

- `platformOptions`: [`PlatformOptions`](./PlatformOptions) - Configuration of the
  [application and entity](https://www.infobip.com/docs/cpaas-x/application-and-entity-management)
  that the call should be associated with. Default value is `PlatformOptions.builder().build()`.
  Cannot be null.

### Returns

- [`WebrtcCallOptions.Builder`](./WebrtcCallOptions#builder-class) - Instance of the builder.

### Example

```java
PlatformOptions platformOptions = PlatformOptions.builder().applicationId("my-app-id").build();
WebrtcCallOptions.Builder webrtcCallOptionsBuilder = WebrtcCallOptions.builder().platformOptions(platformOptions);
```

\
\
<a name="builder-build"></a>

## `build()`

### Description

Builds a new instance of the `WebrtcCallOptions`.

### Arguments

- `none`

### Returns

- [`WebrtcCallOptions`](./WebrtcCallOptions) - Instance of the `WebrtcCallOptions`.

### Example

```java
WebrtcCallOptions.Builder webrtcCallOptionsBuilder = WebrtcCallOptions.builder();
WebrtcCallOptions webrtcCallOptions = webrtcCallOptionsBuilder.build();
```
