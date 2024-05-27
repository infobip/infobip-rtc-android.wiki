> **Note**: Your video filter implementation needs to implement this interface.
> For example implementations that fit common use cases, take a look at
> our [`RTC extensions library`](https://github.com/infobip/infobip-rtc-extensions-android).

- [`void start(int width, int height, int sourceFps, Context context, Handler capturerHandler, RTCCapturerObserver cameraCaptureObserver, VideoFilter.EventListener listener)`](#start)
- [`void stop()`](#stop)
- [`RTCCapturerObserver getCapturerObserver()`](#get-capturer-observer)
- [`interface EventListener`](#event-listener-interface)

\
\
<a name="start"></a>

## `start(width, height, sourceFps, context, capturerHandler, cameraCaptureObserver, listener)`

### Description

Initialize the video filter with the specified parameters and prepare to process video frames. The
provided observer should be notified of any filtered frames, while the listener handles any initialization errors
asynchronously.

### Arguments

- `width`: [`int`](https://developer.android.com/reference/java/lang/Integer) - The width of the source camera stream.
- `height`: [`int`](https://developer.android.com/reference/java/lang/Integer) - The height of the source camera stream.
- `sourceFps`: [`int`](https://developer.android.com/reference/java/lang/Integer) - The framerate of the source camera
  stream.
- `context`: [`Context`](https://developer.android.com/reference/android/content/Context) - An instance of
  the `android.content.Context` class.
- `capturerHandler`: [`Handler`](https://developer.android.com/reference/android/os/Handler) - A handler object managing the video capturer thread.
  All observer invocations must be on the provided handler.
- `cameraCaptureObserver`: [`CapturerObserver`](https://chromium.googlesource.com/external/webrtc/+/HEAD/sdk/android/api/org/webrtc/CapturerObserver.java) -
  An observer object which should be notified for filtered frames.
- `listener`: [`VideoFilter.EventListener`](./VideoFilter#event-listener-interface) - A listener instance which you can
  use to asynchronously notify the video filter about initialization errors.

### Returns

- `N/A`

\
\
<a name="stop"></a>

## `stop()`

### Description

Stop the video filter. All associated resources should be deallocated as the video
filter may not be started again and the instance could be discarded. 
A stopped filter may be started again, using the `start` method. This method is guaranteed to be
called exactly once after each invocation of `start`, including if the initialization fails.

### Returns

- `N/A`

\
\
<a name="get-capturer-observer"></a>

## `getCapturerObserver()`

### Description

This method returns the capturer observer object associated with the video filter. It will be invoked after
initialization and returned observer will be used by the video source to provide captured video frames to the filter for
processing.

### Arguments

- `none`

### Returns

- [`CapturerObserver`](./RTCCapturerObserver) -
  The capturer observer object that should be used by the video source to pass captured video frames.

\
\
<a name="event-listener-interface"></a>

## `EventListener`

- [`void onError(VideoFilterException exception)`](#on-error)

------------------------------------------------------------------------------------------------------------------------

\
\
<a name="on-error"></a>

## `onError(exception)`

### Description

This method is invoked when the initialization of the video filter encounters an error. The provided exception describes
the reason for the failure. The video filter is assumed to be unusable after this and will be stopped and discarded.

### Arguments

- `exception`: [`VideoFilterException`](./VideoFilterException) - An exception describing why initiation failed.

### Returns

- `N/A`