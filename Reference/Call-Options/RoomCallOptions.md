- [`static RoomCallOptions.Builder builder()`](#builder)
- [`boolean isAudio()`](#is-audio)
- [`AudioOptions getAudioOptions()`](#get-audio-options)
- [`boolean isVideo()`](#is-video)
- [`VideoOptions getVideoOptions()`](#get-video-options)

\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates builder instance used to build a new instance of `RoomCallOptions`.

### Arguments

- `none`

### Returns

- [`RoomCallOptions.Builder`](./RoomCallOptions) - instance of builder.

### Example

```java
RoomCallOptions.Builder builder = RoomCallOptions.builder();
RoomCallOptions roomCallOptions = builder.build();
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
boolean audio = RoomCallOptions.builder().audio(true).build().isAudio();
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
AudioOptions audioOptions = AudioOptions.builder().build();
AudioOptions audioOptions = RoomCallOptions.builder().audioOptions(audioOptions).build().getAudioOptions();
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
boolean video = RoomCallOptions.builder().video(true).build().isVideo();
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
VideoOptions videoOptions = VideoOptions.builder().cameraOrientation(VideoOptions.CameraOrientation.BACK).build();
VideoOptions videoOptions = RoomCallOptions.builder().videoOptions(videoOptions).build().getVideoOptions();
```
