- [`void onCapturerStarted(boolean success)`](#on-capturer-started)
- [`void onCapturerStopped()`](#on-capturer-stopped)
- [`void onFrameCaptured(VideoFrame frame)`](#on-frame-captured)

\
\
<a name="on-capturer-started"></a>

## `onCapturerStarted(success)`

### Description

Notify if the capturer has been started successfully or not.

### Arguments

- `success`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Flag indicating whether the
  operation has been successful.

### Returns

- `N/A`

\
\
<a name="on-capturer-stopped"></a>

## `onCapturerStopped()`

### Description

Notify that the capturer has been stopped.

### Returns

- `N/A`

\
\
<a name="on-frame-captured"></a>

## `onFrameCaptured(frame)`

### Description

Delivers a captured frame.

### Arguments

- `frame`: [`VideoFrame`](https://chromium.googlesource.com/external/webrtc/+/HEAD/sdk/android/api/org/webrtc/VideoFrame.java) -
  The video frame to send downstream.

### Returns

- `N/A`
