The video filter manager, handling all frame encoding and decoding and
lifecycle management. Ensuring video filter implementations only need to
provide the image transformation logic and emit filtered frames.

- [`getVideoFilter()`](#get-video-filter)
- [`notifyError(VideoFilterException error)`](#notify-error)
- [`notifyFrameProcessed(Bitmap frame, int rotation, long timestampNs)`](#notify-frame-processed)
- [`configureFramerate(int filterFps)`](#configure-framerate)
- [`getFilterHandler()`](#get-filter-handler)
- [`getCurrentFramerate()`](#get-current-framerate)

\
\
<a name="get-video-filter"></a>

## `getVideoFilter()`

### Description

Returns the inner video filter performing the filtering logic.

### Returns

- [`VideoFilter`](./VideoFilter) - The currently contained video filter.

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

- `frame`: [`Bitmap`](https://developer.android.com/reference/android/graphics/Bitmap) - The filtered frame that should be sent.
- `rotation`: [`int`](https://developer.android.com/reference/java/lang/Integer) - The rotation of the frame. Useful if your
  filtering logic needs to know whether the video isn't upright (e.g. device is upside down).
- `timestampNs`: [`Long`](https://developer.android.com/reference/java/lang/Long) - Timestamp of the frame in nano seconds.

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


\
\
<a name="configure-framerate"></a>

## `configureFramerate(filterFps)`

- `filterFps`: [`int`](https://developer.android.com/reference/java/lang/Integer) -The requested framerate.

### Description

Configure what framerate the video filter should request filtered frames with. Doesn't affect 
the source framerate. The effective framerate is `min(sourceFramerate, filterFramerate)`.
If the filter configured to operate on a lower framerate than the source generates, frameskipping
will occur. For example, if the source feed is 30 fps, while the video filter is configured to operate
at 15 fps, every second frame will be skipped to avoid hiccups while still meeting the requirements.

### Returns

- `N/A`

\
\
<a name="get-current-framerate"></a>

## `getCurrentFramerate()`

### Description

Returns the current effective framerate the currently active video filter produces frames.

### Returns

- [`int`](https://developer.android.com/reference/java/lang/Integer) - The current framerate.

