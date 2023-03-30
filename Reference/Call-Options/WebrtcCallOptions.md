# `extends` [`CallOptions`](./CallOptions)

- [`static WebrtcCallOptions.Builder builder()`](#builder)
- [`boolean isVideo()`](#is-video)
- [`VideoOptions getVideoOptions()`](#get-video-options)
- [`Map<String, String> getCustomData()`](#get-custom-data)

\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates builder instance used to build a new instance of `WebrtcCallOptions`.

### Arguments

- `none`

### Returns

- [`WebrtcCallOptions.Builder`](./WebrtcCallOptions) - instance of builder.

### Example

```java
WebrtcCallOptions.Builder builder = WebrtcCallOptions.builder();
WebrtcCallOptions webrtcCallOptions = builder.build();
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
boolean video = WebrtcCallOptions.builder().video(true).build().isVideo();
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
WebrtcCallOptions webrtcCallOptions = WebrtcCallOptions.builder()
        .videoOptions(VideoOptions.builder().cameraOrientation(VideoOptions.CameraOrientation.BACK).build())
        .build();
VideoOptions videoOptions = webrtcCallOptions.getVideoOptions();
```

\
\
<a name="get-custom-data"></a>

## `Map<String, String> getCustomData()`

### Description

Getter for the `customData` field.

### Arguments

- `none`

### Returns

- [`Map<String, String>`](https://developer.android.com/reference/java/util/Map) - Value of the `customData` field containing custom additional information.

### Example

```java
Map<String, String> customData = webrtcCallOptions.getCustomData()
```
