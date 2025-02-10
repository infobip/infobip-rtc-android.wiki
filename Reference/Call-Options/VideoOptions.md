- [`static VideoOptions.Builder builder()`](#builder)
- [`VideoOptions.CameraOrientation getCameraOrientation()`](#get-camera-orientation)
- [`VideoOptions.VideoMode getVideoMode()`](#get-video-mode)
- [`VideoFilter getVideoFilter()`](#get-video-filter)
- [`int getCameraVideoFrameRate()`](#get-camera-video-frame-rate)
- [`int getScreenShareFrameRate()`](#get-screen-share-frame-rate)
- [`static class Builder`](#builder-class)

\
\
<a name="builder"></a>

## `builder()`

### Description

Creates a builder instance used to build a new instance of `VideoOptions`.

### Arguments

- `none`

### Returns

- [`VideoOptions.Builder`](./VideoOptions#builder-class) - Instance of the builder.

### Example

```java
VideoOptions.Builder builder = VideoOptions.builder();
```

\
\
<a name="get-camera-orientation"></a>

## `getCameraOrientation()`

### Description

Getter for the `cameraOrientation` field.

### Arguments

- `none`

### Returns

- [`VideoOptions.CameraOrientation`](./CameraOrientation) - The value of the `cameraOrientation` field which configures
  the camera's orientation.

### Example

```java
VideoOptions videoOptions = VideoOptions.builder()
        .cameraOrientation(VideoOptions.CameraOrientation.FRONT)
        .build();
VideoOptions.CameraOrientation cameraOrientation = videoOptions.getCameraOrientation();
```

\
\
<a name="get-video-mode"></a>

## `getVideoMode()`

### Description

Getter for the `videoMode` field.

### Arguments

- `none`

### Returns

- [`VideoOptions.VideoMode`](./VideoMode) - The value of the `videoMode` field which configures the mode of subscription
  to available video streams.

### Example

```java
VideoOptions videoOptions = VideoOptions.builder()
        .videoMode(VideoOptions.VideoMode.PRESENTATION)
        .build();
VideoOptions.VideoMode videoMode = videoOptions.getVideoMode();
```

\
\
<a name="get-video-filter"></a>

## `getVideoFilter()`

### Description

Getter for the `videoFilter` field.

### Arguments

- `none`

### Returns

- [`VideoFilter`](./VideoFilter) - The value of the `videoFilter` field, which represents the video filter to be applied
  on the camera video stream.

### Example

```java
// Create a VideoOptions object with a video filter
VideoOptions videoOptions = VideoOptions.builder()
        .videoFilter(createVideoFilter())
        .build();

// Get the video filter from the VideoOptions object
VideoFilter videoFilter = videoOptions.getVideoFilter();
```

\
\
<a name="get-camera-video-frame-rate"></a>

## `getCameraVideoFrameRate()`

### Description

Getter for the `cameraVideoFrameRate` field.

### Arguments

- `none`

### Returns

- [`int`](https://developer.android.com/reference/java/lang/Integer) - The value of the `cameraVideoFrameRate` field
  representing frame rate of the camera video. The value ranges from 1 to 30 frames per second (fps).

### Example

```java
VideoOptions videoOptions = VideoOptions.builder()
        .cameraVideoFrameRate(15)
        .build();
int cameraVideoFrameRate = videoOptions.getCameraVideoFrameRate();
```

\
\
<a name="get-screen-share-frame-rate"></a>

## `getScreenShareFrameRate()`

### Description

Getter for the `screenShareFrameRate` field.

### Arguments

- `none`

### Returns

- [`int`](https://developer.android.com/reference/java/lang/Integer) - The value of the `screenShareFrameRate` field
  representing frame rate of the screen share video. The value ranges from 1 to 30 frames per second (fps).

### Example

```java
VideoOptions videoOptions = VideoOptions.builder()
        .screenShareFrameRate(10)
        .build();
int screenShareFrameRate = videoOptions.getScreenShareFrameRate();
```

\
\
<a name="builder-class"></a>

## `Builder`

- [`Builder cameraOrientation(CameraOrientation cameraOrientation)`](#builder-camera-orientation)
- [`Builder videoMode(VideoMode videoMode)`](#builder-video-mode)
- [`Builder videoFilter(VideoFilter videoFilter)`](#builder-video-filter)
- [`Builder cameraVideoFrameRate(int cameraVideoFrameRate)`](#builder-camera-video-frame-rate)
- [`Builder screenShareFrameRate(int screenShareFrameRate)`](#builder-screen-share-frame-rate)
- [`VideoOptions build()`](#builder-build)

------------------------------------------------------------------------------------------------------------------------

\
\
<a name="builder-camera-orientation"></a>

## `cameraOrientation(cameraOrientation)`

### Description

Setter for the `cameraOrientation` field.

### Arguments

- `cameraOrientation`: [`CameraOrientation`](./CameraOrientation) - Camera's orientation.
  [`CameraOrientation.FRONT`](./CameraOrientation#front) by default.

### Returns

- [`VideoOptions.Builder`](./VideoOptions#builder-class) - Instance of the builder.

### Example

```java
VideoOptions.Builder videoOptionsBuilder = VideoOptions.builder().cameraOrientation(CameraOrientation.FRONT);
```

\
\
<a name="builder-video-mode"></a>

## `videoMode(videoMode)`

### Description

Setter for the `videoMode` field.

### Arguments

- `videoMode`: [`VideoMode`](./VideoMode) - Mode of subscription to available video streams.
  [`VideoMode.PRESENTATION`](./VideoMode#presentation) by default.

### Returns

- [`VideoOptions.Builder`](./VideoOptions#builder-class) - Instance of the builder.

### Example

```java
VideoOptions.Builder videoOptionsBuilder = VideoOptions.builder().videoMode(VideoMode.PRESENTATION);
```

\
\
<a name="builder-video-filter"></a>

## `videoFilter(videoFilter)`

### Description

Setter for the `videoFilter` field.

### Arguments

- `videoFilter`: [`VideoFilter`](./VideoFilter) - The object that represents the video filter to be applied on the
  camera video stream. Default value is `null`.

### Returns

- [`VideoOptions.Builder`](./VideoOptions#builder-class) - Instance of the builder.

### Example

```java
// Create a VideoOptions.Builder object and set the video filter
VideoOptions.Builder videoOptionsBuilder = VideoOptions.builder().videoFilter(createVideoFilter());
```

\
\
<a name="builder-camera-video-frame-rate"></a>

## `cameraVideoFrameRate(cameraVideoFrameRate)`

### Description

Setter for the `cameraVideoFrameRate` field.

### Arguments

- `cameraVideoFrameRate`: [`int`](https://developer.android.com/reference/java/lang/Integer) - Frame rate of the camera
  video. `24` frames per second (fps) by default.

### Returns

- [`VideoOptions.Builder`](./VideoOptions#builder-class) - Instance of the builder.

### Example

```java
VideoOptions.Builder videoOptionsBuilder = VideoOptions.builder().cameraVideoFrameRate(15);
```

\
\
<a name="builder-screen-share-frame-rate"></a>

## `screenShareFrameRate(screenShareFrameRate)`

### Description

Setter for the `screenShareFrameRate` field.

### Arguments

- `screenShareFrameRate`: [`int`](https://developer.android.com/reference/java/lang/Integer) - Frame rate of the screen
  share video. `8` frames per second (fps) by default.

### Returns

- [`VideoOptions.Builder`](./VideoOptions#builder-class) - Instance of the builder.

### Example

```java
VideoOptions.Builder videoOptionsBuilder = VideoOptions.builder().screenShareFrameRate(10);
```

\
\
<a name="builder-build"></a>

## `build()`

### Description

Builds a new instance of the `VideoOptions`.

### Arguments

- `none`

### Returns

- [`VideoOptions`](./VideoOptions) - Instance of the `VideoOptions`.

### Example

```java
VideoOptions.Builder videoOptionsBuilder = VideoOptions.builder();
VideoOptions videoOptions = videoOptionsBuilder.build();
```
