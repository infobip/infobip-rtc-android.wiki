- [`static VideoOptions.Builder builder()`](#builder)
- [`VideoOptions.CameraOrientation getCameraOrientation()`](#get-camera-orientation)
- [`VideoOptions.VideoMode getVideoMode()`](#get-video-mode)

\
\
<a name="builder"></a>

## `builder()`

### Description

Creates builder instance used to build a new instance of `VideoOptions`.

### Arguments

- `none`

### Returns

- [`VideoOptions.Builder`](./VideoOptions) - instance of builder.

### Example

```java
VideoOptions.Builder builder = VideoOptions.builder();
VideoOptions videoOptions = builder.build();
```

\
\
<a name="get-camera-orientation"></a>

## `getCameraOrientation()`

### Description

Getter for `cameraOrientation` field.

### Arguments

- `none`

### Returns

- [`VideoOptions.CameraOrientation`](./CameraOrientation) - value of `cameraOrientation` field.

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

Getter for `videoMode` field.

### Arguments

- `none`

### Returns

- [`VideoOptions.VideoMode`](./VideoMode) - value of `videoMode` field.

### Example

```java
VideoOptions videoOptions = VideoOptions.builder()
        .videoMode(VideoOptions.VideoMode.PRESENTATION)
        .build();
VideoOptions.VideoMode videoMode = videoOptions.getVideoMode();
```
