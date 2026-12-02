- [`static RoomCallOptions.Builder builder()`](#builder)
- [`boolean isAudio()`](#is-audio)
- [`AudioOptions getAudioOptions()`](#get-audio-options)
- [`boolean isVideo()`](#is-video)
- [`VideoOptions getVideoOptions()`](#get-video-options)
- [`RecordingOptions getRecordingOptions()`](#get-recording-options)
- [`Map<String, String> getCustomData()`](#get-custom-data)
- [`boolean isDataChannel()`](#is-data-channel)
- [`boolean isAutoReconnect()`](#is-auto-reconnect)
- [`PlatformOptions getPlatformOptions()`](#get-platform-options)
- [`static class Builder`](#builder-class)

\
\
<a name="builder"></a>

## `builder()`

### Description

Creates a builder instance used to build a new instance of `RoomCallOptions`.

### Arguments

- `none`

### Returns

- [`RoomCallOptions.Builder`](./RoomCallOptions#builder-class) - Instance of the builder.

### Example

```java
RoomCallOptions.Builder roomCallOptionsBuilder = RoomCallOptions.builder();
```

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
RoomCallOptions roomCallOptions = RoomCallOptions.builder().audio(false).build();
boolean audio = roomCallOptions.isAudio();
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
RoomCallOptions roomCallOptions = RoomCallOptions.builder()
        .audioOptions(AudioOptions.builder().lowDataMode(true).build())
        .build();
AudioOptions audioOptions = roomCallOptions.getAudioOptions();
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
RoomCallOptions roomCallOptions = RoomCallOptions.builder().video(true).build();
boolean video = roomCallOptions.isVideo();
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
RoomCallOptions roomCallOptions = RoomCallOptions.builder()
        .videoOptions(VideoOptions.builder().cameraOrientation(VideoOptions.CameraOrientation.BACK).build())
        .build();
VideoOptions videoOptions = roomCallOptions.getVideoOptions();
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
RoomCallOptions roomCallOptions = RoomCallOptions.builder()
        .recordingOptions(RecordingOptions.builder().recordingType(RecordingType.AUDIO_AND_VIDEO).build())
        .build();
RecordingOptions recordingOptions = roomCallOptions.getRecordingOptions();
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
RoomCallOptions roomCallOptions = RoomCallOptions.builder()
        .customData(Map.of("username", "Alice"))
        .build();
Map<String, String> customData = roomCallOptions.getCustomData();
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
RoomCallOptions roomCallOptions = RoomCallOptions.builder().dataChannel(true).build();
boolean dataChannel = roomCallOptions.isDataChannel();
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
  indicating whether the call should initiate reconnecting process when the connection is lost.

### Example

```java
RoomCallOptions roomCallOptions = RoomCallOptions.builder().autoReconnect(true).build();
boolean autoReconnect = roomCallOptions.isAutoReconnect();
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
RoomCallOptions roomCallOptions = RoomCallOptions.builder()
        .platformOptions(PlatformOptions.builder().applicationId("my-app-id").build())
        .build();
PlatformOptions platformOptions = roomCallOptions.getPlatformOptions();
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
- [`RoomCallOptions build()`](#builder-build)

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

- [`RoomCallOptions.Builder`](./RoomCallOptions#builder-class) - Instance of the builder.

### Example

```java
RoomCallOptions.Builder roomCallOptionsBuilder = RoomCallOptions.builder().audio(false);
```

\
\
<a name="builder-video"></a>

## `video(video)`

### Description

Setter for the `video` field.

### Arguments

- `video`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the video should be
  enabled. Disabled by default.

### Returns

- [`RoomCallOptions.Builder`](./RoomCallOptions#builder-class) - Instance of the builder.

### Example

```java
RoomCallOptions.Builder roomCallOptionsBuilder = RoomCallOptions.builder().video(true);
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

- [`RoomCallOptions.Builder`](./RoomCallOptions#builder-class) - Instance of the builder.

### Example

```java
AudioOptions audioOptions = AudioOptions.builder().lowDataMode(true).build();
RoomCallOptions.Builder roomCallOptionsBuilder = RoomCallOptions.builder().audioOptions(audioOptions);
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

- [`RoomCallOptions.Builder`](./RoomCallOptions#builder-class) - Instance of the builder.

### Example

```java
VideoOptions videoOptions = VideoOptions.builder().cameraOrientation(VideoOptions.CameraOrientation.BACK).build();
RoomCallOptions.Builder roomCallOptionsBuilder = RoomCallOptions.builder().videoOptions(videoOptions);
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

- [`RoomCallOptions.Builder`](./RoomCallOptions#builder-class) - Instance of the builder.

### Example

```java
RecordingOptions recordingOptions = RecordingOptions.Builder.recordingType(RecordingType.AUDIO_AND_VIDEO).build();
RoomCallOptions.Builder roomCallOptionsBuilder = RoomCallOptions.builder().recordingOptions(recordingOptions);
```

\
\
<a name="builder-custom-data"></a>

## `customData(customData)`

### Description

Setter for the `customData` field.

### Arguments

- `customData`: [`Map<String, String>`](https://developer.android.com/reference/java/util/Map) - Object containing
  custom additional information related to the outgoing call. Empty by default.

### Returns

- [`RoomCallOptions.Builder`](./RoomCallOptions#builder-class) - Instance of the builder.

### Example

```java
Map<String, String> customData = Map.of("username", "Alice");
RoomCallOptions.Builder roomCallOptionsBuilder = RoomCallOptions.builder().customData(customData);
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

- [`RoomCallOptions.Builder`](./RoomCallOptions#builder-class) - Instance of the builder.

### Example

```java
RoomCallOptions.Builder roomCallOptionsBuilder = RoomCallOptions.builder().dataChannel(true);
```

\
\
<a name="builder-auto-reconnect"></a>

## `autoReconnect(autoReconnect)`

### Description

Setter for the `autoReconnect` field.

### Arguments

- `autoReconnect`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the room call
  should initiate reconnecting process when the connection is lost.

### Returns

- [`RoomCallOptions.Builder`](./RoomCallOptions#builder-class) - Instance of the builder.

### Example

```java
RoomCallOptions.Builder roomCallOptionsBuilder = RoomCallOptions.builder().autoReconnect(true);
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

- [`RoomCallOptions.Builder`](./RoomCallOptions#builder-class) - Instance of the builder.

### Example

```java
PlatformOptions platformOptions = PlatformOptions.builder().applicationId("my-app-id").build();
RoomCallOptions.Builder roomCallOptionsBuilder = RoomCallOptions.builder().platformOptions(platformOptions);
```

\
\
<a name="builder-build"></a>

## `build()`

### Description

Builds a new instance of the `RoomCallOptions`.

### Arguments

- `none`

### Returns

- [`RoomCallOptions`](./RoomCallOptions) - Instance of the `RoomCallOptions`.

### Example

```java
RoomCallOptions.Builder roomCallOptionsBuilder = RoomCallOptions.builder();
RoomCallOptions roomCallOptions = roomCallOptionsBuilder.build();
```
