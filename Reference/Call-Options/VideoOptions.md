- [`static VideoOptions.Builder builder()`](#builder)
- [`VideoOptions.CameraOrientation getCameraOrientation()`](#get-camera-orientation)
- [`VideoOptions.VideoMode getVideoMode()`](#get-video-mode)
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

- [`VideoOptions.CameraOrientation`](./CameraOrientation) - Value of the `cameraOrientation` field which configures the
  camera's orientation.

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

- [`VideoOptions.VideoMode`](./VideoMode) - Value of the `videoMode` field which configures the mode of subscription to 
  available video streams.

### Example

```java
VideoOptions videoOptions = VideoOptions.builder()
        .videoMode(VideoOptions.VideoMode.PRESENTATION)
        .build();
VideoOptions.VideoMode videoMode = videoOptions.getVideoMode();
```

\
\
<a name="builder-class"></a>

## `Builder`

- [`Builder cameraOrientation(CameraOrientation cameraOrientation)`](#builder-camera-orientation)
- [`Builder videoMode(VideoMode videoMode)`](#builder-video-mode)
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