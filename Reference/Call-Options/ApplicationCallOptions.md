- [`static ApplicationCallOptions.Builder builder()`](#builder)
- [`boolean isAudio()`](#is-audio)
- [`AudioOptions getAudioOptions()`](#get-audio-options)
- [`boolean isVideo()`](#is-video)
- [`VideoOptions getVideoOptions()`](#get-video-options)
- [`Map<String, String> getCustomData()`](#get-custom-data)

\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates builder instance used to build a new instance of `ApplicationCallOptions`.

### Arguments

- `none`

### Returns

- [`ApplicationCallOptions.Builder`](./ApplicationCallOptions) - instance of builder.

### Example

```java
ApplicationCallOptions.Builder builder = ApplicationCallOptions.builder();
ApplicationCallOptions options = builder.build();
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
boolean audio = ApplicationCallOptions.builder().audio(true).build().isAudio();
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
ApplicationCallOptions applicationCallOptions = ApplicationCallOptions.builder()
        .audioOptions(AudioOptions.builder().build())
        .build();
AudioOptions audioOptions = applicationCallOptions.getAudioOptions();
```

\
\
<a name="is-video"></a>

## `boolean isVideo()`

### Description

Getter for `video` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - value of `video` field.

### Example

```java
boolean video = ApplicationCallOptions.builder().video(true).build().isVideo();
```

\
\
<a name="get-video-options"></a>

## `VideoOptions getVideoOptions()`

### Description

Getter for `videoOptions` field.

### Arguments

- `none`

### Returns

- [`VideoOptions`](./VideoOptions) - value of `videoOptions` field.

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

## `Map<String, String> getCustomData()`

### Description

Getter for `customData` field.

### Arguments

- `none`

### Returns

- [`Map<String, String>`](https://developer.android.com/reference/java/util/Map) - Value of the `customData` field
  representing the additional custom information added to the call options

### Example

```java
ApplicationCallOptions options = ApplicationCallOptions.builder().customData(Map.of("username", "Alice")).build();
Map<String, String> customData = options.getCustomData();
```
