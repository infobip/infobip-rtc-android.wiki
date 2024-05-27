# `implements` [`VideoFilter`](./VideoFilter)

An abstract implementation of video filtering, handling all frame encoding and decoding and
lifecycle management. Subclasses only need to provide the image transformation logic and emit
filtered frames.

Abstract methods that need to be implemented by subclasses:
- [`onStart(int width, int height, int sourceFps, Context context)`](#on-start)
- [`onStop()`](#on-stop)
- [`applyFilter(Bitmap frame, int rotation, long timestampNs)`](#apply-filter)

Useful methods that are available to subclasses:
- [`notifyError(VideoFilterException error)`](#notify-error)
- [`notifyFrameProcessed(Bitmap frame, int rotation, long timestampNs)`](#notify-frame-processed)
- [`getFilterHandler()`](#get-filter-handler)
- [`configureFramerate(int filterFps)`](#configure-framerate)

Useful public methods:
- [`getCurrentFramerate()`](#get-current-framerate)

\
\
<a name="on-start"></a>

## `onStart(width, height, sourceFps, context)`

### Description

Lifecycle method invoked when the filter has been started. You should allocate
any resources needed for filtering here.

### Returns

- `N/A`


\
\
<a name="on-stop"></a>

## `onStop()`

### Description

Lifecycle method invoked when the filter has been stopped. You should deallocate
any resources previously allocated here. Note that this method shouldn't leave the
filter in an invalid state, as the filter can be started again at a later time.

### Returns

- `N/A`


\
\
<a name="apply-filter"></a>

## `applyFilter(frame, rotation, timestampNs)`

### Description

Called once per frame. This should execute the filter logic and generate a new frame
containing the filtered frame to use as video output.

### Returns

- `N/A`



\
\
<a name="notify-error"></a>

## `notifyError(error)`

### Description

If the video filter encounters an unrecoverable error which wasn't thrown synchronously
during initialization, it should be reported through this method. Once called, the video filter
will be stopped and removed, falling back to the unfiltered video stream.

### Returns

- `N/A`


\
\
<a name="notify-frame-processed"></a>

## `notifyFrameProcessed(frame, rotation, timestampNs)`

### Description

When `applyFilter` is called, once the filtered frame is ready, the video filter should be
notified using this method. The supplied frame is encoded and sent as video output.

### Returns

- `N/A`



\
\
<a name="get-filter-handler"></a>

## `getFilterHandler()`

### Description

Returns a reference to the video filter thread handler. Only valid while the video filter is running
(i.e. after `start` and before `stop` have been invoked).

### Returns

- [`Handler`](https://developer.android.com/reference/android/os/Handler) - A reference to the handler for the 
  corresponding video filter thread.


- [`configureFramerate(int filterFps)`](#configure-framerate)

\
\
<a name="configure-framerate"></a>

## `configureFramerate(filterFps)`

### Description

Configure what framerate the video filter should request filtered frames with. Doesn't affect 
the source framerate. The effective framerate is `min(sourceFramerate, filterFramerate)`.
If the filter configured to operate on a lower framerate than the source generates, frameskipping
will occur. For example, if the source feed is 30 fps, while the video filter is configured to operate
at 15 fps, every second frame will be skipped to avoid hiccups while still meeting the requirements.

### Returns

- [`Handler`](https://developer.android.com/reference/android/os/Handler) - A reference to the handler for the
  corresponding video filter thread.
