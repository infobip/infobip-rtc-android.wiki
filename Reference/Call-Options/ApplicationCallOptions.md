- [`static ApplicationCallOptions.Builder builder()`](#builder)
- [`boolean isAudio()`](#is-audio)
- [`AudioOptions getAudioOptions()`](#get-audio-options)
- [`boolean isVideo()`](#is-video)
- [`VideoOptions getVideoOptions()`](#get-video-options)
- [`Map<String, String> getCustomData()`](#get-custom-data)
- [`boolean isDataChannel()`](#is-data-channel)
- [`PlatformOptions getPlatformOptions()`](#get-platform-options)
- [`boolean isAutoReconnect()`](#is-auto-reconnect)
- [`static class Builder`](#builder-class)

\
\
<a name="builder"></a>

## `builder()`

### Description

Creates a builder instance used to build a new instance of `ApplicationCallOptions`.

### Arguments

- `none`

### Returns

- [`ApplicationCallOptions.Builder`](./ApplicationCallOptions#builder-class) - Instance of the builder.

### Example

```java
ApplicationCallOptions.Builder applicationCallOptionsBuilder = ApplicationCallOptions.builder();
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
ApplicationCallOptions applicationCallOptions = ApplicationCallOptions.builder().audio(false).build();
boolean audio = applicationCallOptions.isAudio();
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
ApplicationCallOptions applicationCallOptions = ApplicationCallOptions.builder()
        .audioOptions(AudioOptions.builder().lowDataMode(true).build())
        .build();
AudioOptions audioOptions = applicationCallOptions.getAudioOptions();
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
ApplicationCallOptions applicationCallOptions = ApplicationCallOptions.builder().video(true).build();
boolean video = applicationCallOptions.isVideo();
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
ApplicationCallOptions applicationCallOptions = ApplicationCallOptions.builder()
        .videoOptions(VideoOptions.builder().cameraOrientation(VideoOptions.CameraOrientation.BACK).build())
        .build();
VideoOptions videoOptions = applicationCallOptions.getVideoOptions();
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
ApplicationCallOptions options = ApplicationCallOptions.builder().customData(Map.of("username", "Alice")).build();
Map<String, String> customData = options.getCustomData();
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
ApplicationCallOptions applicationCallOptions = ApplicationCallOptions.builder().dataChannel(true).build();
boolean dataChannel = applicationCallOptions.isDataChannel();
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

- [`PlatformOptions`](./PlatformOptions) - The value of the `platformOptions` field. For more
  details, see [documentation](https://www.infobip.com/docs/cpaas-x/application-and-entity-management).

### Example

```java
ApplicationCallOptions applicationCallOptions = ApplicationCallOptions.builder()
        .platformOptions(PlatformOptions.builder().applicationId("my-application-id").entityId("my-entity-id").build())
        .build();
PlatformOptions platformOptions = applicationCallOptions.getPlatformOptions();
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
ApplicationCallOptions applicationCallOptions = ApplicationCallOptions.builder().autoReconnect(true).build();
boolean autoReconnectEnabled = applicationCallOptions.isAutoReconnect();
```

\
\
<a name="builder-class"></a>

## `Builder`

- [`Builder audio(boolean audio)`](#builder-audio)
- [`Builder video(boolean video)`](#builder-video)
- [`Builder audioOptions(AudioOptions audioOptions)`](#builder-audio-options)
- [`Builder videoOptions(VideoOptions videoOptions)`](#builder-video-options)
- [`Builder customData(Map<String, String> customData)`](#builder-custom-data)
- [`Builder dataChannel(boolean dataChannel)`](#builder-data-channel)
- [`Builder platformOptions(PlatformOptions platformOptions)`](#builder-platform-options)
- [`Builder autoReconnect(boolean autoReconnect)`](#builder-auto-reconnect)
- [`ApplicationCallOptions build()`](#builder-build)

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

- [`ApplicationCallOptions.Builder`](./ApplicationCallOptions#builder-class) - Instance of the builder.

### Example

```java
ApplicationCallOptions.Builder applicationCallOptionsBuilder = ApplicationCallOptions.builder().audio(false);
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

- [`ApplicationCallOptions.Builder`](./ApplicationCallOptions#builder-class) - Instance of the builder.

### Example

```java
ApplicationCallOptions.Builder applicationCallOptionsBuilder = ApplicationCallOptions.builder().video(true);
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

- [`ApplicationCallOptions.Builder`](./ApplicationCallOptions#builder-class) - Instance of the builder.

### Example

```java
AudioOptions audioOptions = AudioOptions.builder().lowDataMode(true).build();
ApplicationCallOptions.Builder applicationCallOptionsBuilder = ApplicationCallOptions.builder().audioOptions(audioOptions);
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

- [`ApplicationCallOptions.Builder`](./ApplicationCallOptions#builder-class) - Instance of the builder.

### Example

```java
VideoOptions videoOptions = VideoOptions.builder().cameraOrientation(VideoOptions.CameraOrientation.BACK).build();
ApplicationCallOptions.Builder applicationCallOptionsBuilder = ApplicationCallOptions.builder().videoOptions(videoOptions);
```

\
\
<a name="builder-custom-data"></a>

## `customData(customData)`

### Description

Setter for the `customData` field.

### Arguments

- `customData`: [`Map<String, String>`](https://developer.android.com/reference/java/util/Map) - Object containing
  custom additional information. Empty by default. This object will be forwarded to the backend application.

### Returns

- [`ApplicationCallOptions.Builder`](./ApplicationCallOptions#builder-class) - Instance of the builder.

### Example

```java
Map<String, String> customData = Map.of("username", "Alice");
ApplicationCallOptions.Builder applicationCallOptionsBuilder = ApplicationCallOptions.builder().customData(customData);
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

- [`ApplicationCallOptions.Builder`](./ApplicationCallOptions#builder-class) - Instance of the builder.

### Example

```java
ApplicationCallOptions.Builder applicationCallOptionsBuilder = ApplicationCallOptions.builder().dataChannel(true);
```

\
\
<a name="builder-platform-options"></a>

## `platformOptions(platformOptions)`

### Description

Setter for the `platformOptions` field.

### Arguments

- `platformOptions`: [`PlatformOptions`](./PlatformOptions) - Configuration of
  the [application and entity](https://www.infobip.com/docs/cpaas-x/application-and-entity-management) that the call
  should be associated with.

### Returns

- [`ApplicationCallOptions.Builder`](./ApplicationCallOptions#builder-class) - Instance of the builder.

### Example

```java
ApplicationCallOptions.Builder applicationCallOptionsBuilder = ApplicationCallOptions.builder()
        .platformOptions(PlatformOptions.builder().applicationId("my-application-id").entityId("my-entity-id").build());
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

- [`ApplicationCallOptions.Builder`](./ApplicationCallOptions#builder-class) - Instance of the builder.

### Example

```java
ApplicationCallOptions.Builder applicationCallOptionsBuilder = ApplicationCallOptions.builder().autoReconnect(true);
```

\
\
<a name="builder-build"></a>

## `build()`

### Description

Builds a new instance of the `ApplicationCallOptions`.

### Arguments

- `none`

### Returns

- [`ApplicationCallOptions`](./ApplicationCallOptions) - Instance of the `ApplicationCallOptions`.

### Example

```java
ApplicationCallOptions.Builder applicationCallOptionsBuilder = ApplicationCallOptions.builder();
ApplicationCallOptions applicationCallOptions = applicationCallOptionsBuilder.build();
```
