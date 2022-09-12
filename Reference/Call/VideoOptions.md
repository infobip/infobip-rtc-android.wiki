- [`static VideoOptions.Builder builder()`](#builder)
- [`VideoOptions.CameraOrientation getCameraOrientation()`](#get-camera-orientation)
\
\
<a name="builder"></a>

## `static builder()`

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
VideoOptions.CameraOrientation cameraOrientation = VideoOptions.builder()
                                                   .cameraOrientation(VideoOptions.CameraOrientation.FRONT)
                                                   .build()
                                                   .getCameraOrientation();
```
