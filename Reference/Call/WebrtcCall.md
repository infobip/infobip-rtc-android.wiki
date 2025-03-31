# `extends` [`Call`](./Call)

- [`WebrtcCallOptions options()`](#options)
- [`Map<String, String> customData()`](#custom-data)
- [`void setEventListener(WebrtcCallEventListener webrtcCallEventListener)`](#set-event-listener)
- [`WebrtcCallEventListener getEventListener()`](#get-event-listener)
- [`void cameraVideo(boolean cameraVideo) throws ActionFailedException`](#camera-video)
- [`void startScreenShare(ScreenCapturer screenCapturer) throws ActionFailedException`](#start-screen-share)
- [`void resetScreenShare()`](#reset-screen-share)
- [`void stopScreenShare() throws ActionFailedException`](#stop-screen-share)
- [`boolean hasCameraVideo()`](#has-camera-video)
- [`boolean hasScreenShare()`](#has-screen-share)
- [`boolen hasRemoteCameraVideo()`](#has-remote-camera-video)
- [`boolean hasRemoteScreenShare()`](#has-remote-screen-share)
- [`RTCVideoTrack localCameraTrack()`](#local-camera-track)
- [`RTCVideoTrack localScreenShareTrack()`](#local-screen-share-track)
- [`RTCVideoTrack remoteCameraTrack()`](#remote-camera-track)
- [`RTCVideoTrack remoteScreenShareTrack()`](#remote-screen-share-track)
- [`void cameraOrientation(VideoOptions.CameraOrientation cameraOrientation`](#set-camera-orientation)
- [`VideoOptions.CameraOrientation cameraOrientation()`](#get-camera-orientation)
- [`void pauseIncomingVideo() throws ActionFailedException`](#pause-incoming-video)
- [`void resumeIncomingVideo() throws ActionFailedException`](#resume-incoming-video)
- [`void setRemoteNetworkQualityEventListener(RemoteNetworkQualityEventListener remoteNetworkQualityEventListener)`](set-remote-network-quality-event-listener)
- [`RemoteNetworkQualityEventListener getRemoteNetworkQualityEventListener()`](get-remote-network-quality-event-listener)
- [`DataChannel dataChannel()`](#data-channel)
- [`VideoFilter getVideoFilter()`](#get-video-filter)
- [`void setVideoFilter(VideoFilter videoFilter)`](#set-video-filter)
- [`void clearVideoFilter()`](#clear-video-filter)
- [`void hangup()`](#hangup)

\
\
<a name="options"></a>

## `options()`

### Description

Returns call options used to construct a Viber call.

### Arguments

- `none`

### Returns

- [`WebrtcCallOptions`](./WebrtcCallOptions) - Call options.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
WebrtcCallOptions webrtcCallOptions = webrtcCall.options();
```

\
\
<a name="custom-data"></a>

## `customData()`

### Description

Getter for the `customData` field.

### Arguments

- `none`

### Returns

- [`Map<String, String>`](https://developer.android.com/reference/java/util/Map) - The value of the `customData` field.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
Map<String, String> customData = webrtcCall.customData();
```

\
\
<a name="set-event-listener"></a>

## `setEventListener(webrtcCallEventListener)`

### Description

Configures event handler for webrtc call events.

### Arguments

- `webrtcCallEventListener`: [`WebrtcCallEventListener`](./WebrtcCallEventListener) - Interface with event methods that
  should be implemented, method per WebRTC call event to be handled.

### Returns

- `N/A`

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    webrtcCall.setEventListener(new DefaultWebrtcCallEventListener() {
        @Override
        public void onRinging(CallRingingEvent callRingingEvent) {
            Toast.makeText(getApplicationContext(), "Ringing!", Toast.LENGTH_LONG);
        }

        @Override
        public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
            Toast.makeText(getApplicationContext(), "Established!", Toast.LENGTH_LONG);
        }

        @Override
        public void onHangup(CallHangupEvent callHangupEvent) {
            Toast.makeText(getApplicationContext(), "Hangup!", Toast.LENGTH_LONG);
        }

        @Override
        public void onError(ErrorEvent errorEvent) {
            Toast.makeText(getApplicationContext(), "Error!", Toast.LENGTH_LONG);
        }
    });
}
```

\
\
<a name="get-event-listener"></a>

## `webrtcCallEventListener()`

### Description

Returns event handler for WebRTC call events.

### Arguments

- `none`

### Returns

- [`WebrtcCallEventListener`](./WebrtcCallEventListener) - Interface that should be implemented in order to handle
  WebRTC call events properly.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
WebrtcCallEventListener webrtcCallEventListener = webrtcCall.getEventListener();
```

\
\
<a name="camera-video"></a>

## `cameraVideo(cameraVideo)`

### Description

Toggles whether camera video should be enabled or not. For video calls it is enabled by default.

### Arguments

- `cameraVideo`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Whether camera video should be
  enabled or not.

### Returns

- `N/A`

### Throws

- [`ActionFailedException`](./ActionFailedException) - if toggling camera video fails for any reason.

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    try {
        webrtcCall.cameraVideo(true);
    } catch (ActionFailedException e) {
        Log.w("WebRTC", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
    }
}
```

\
\
<a name="start-screen-share"></a>

## `startScreenShare(screenCapturer)`

### Description

Starts sharing screen with the remote peer. Needs to be called after CallEstablishedEvent is received.

> Note: Starting from Android 14, screen share must be started from a foreground service. For more information, please
> refer to the [Screen Share](./Screen-Share) tutorial.

### Arguments

- `screenCapturer`: [`ScreenCapturer`](./ScreenCapturer) - Screen capturer used for sharing.

### Returns

- `N/A`

### Throws

- [`ActionFailedException`](./ActionFailedException) - if starting screen share fails for any reason.

### Example

```java
private void startScreenShare(int resultCode, Intent data) {
    try {
        ScreenCapturer screenCapturer = new ScreenCapturer(resultCode, data);
        Call call = InfobipRTC.getInstance().getActiveCall();
        if (call instanceof WebrtcCall) {
            WebrtcCall webrtcCall = (WebrtcCall) call;
            webrtcCall.startScreenShare(screenCapturer);
        }
    } catch (ActionFailedException e) {
        Log.e("ScreenShareService", "Failed to start screen share", e);
    }
}
```

\
\
<a name="reset-screen-share"></a>

## `resetScreenShare()`

### Description

The size of the media projection can change when the device is rotated or the user selects an app window as the capture
region in app screen sharing. The media projection might be letterboxed if the captured content differs from the window
size obtained when screen sharing started.

To prevent this and ensure the projection matches the captured content’s size and aspect ratio, use this method to
resize the capture whenever the content changes - whether due to rotation or a different windowing mode.

> Note: On Android 14 and later, the system automatically handles resizing, so you only need to call this method on
> earlier versions. If called on Android 14 or later, it has no effect as it is ignored.

### Arguments

- `none`

### Returns

- `N/A`

### Example

Specify the configuration changes your app handles by setting the `android:configChanges` attribute of the `<activity>`
element in your `AndroidManifest.xml` file.

> Note: Android handles any configuration changes you don't specify in `configChanges`; that is, the system destroys and
> recreates your app's activities.

For example, enable your app to handle screen size and orientation changes:

```xml

<activity
        android:name=".MainActivity"
        android:configChanges="orientation|screenSize"/>
```

```java
public class MainActivity extends AppCompatActivity {
    @Override
    public void onConfigurationChanged(Configuration newConfig) {
        super.onConfigurationChanged(newConfig);

        // Check for screen size or orientation changes
        if ((newConfig.configChanges & (Configuration.CONFIG_SCREEN_SIZE | Configuration.CONFIG_ORIENTATION)) != 0) {
            Call call = InfobipRTC.getInstance().getActiveCall();
            if (call instanceof WebrtcCall) {
                WebrtcCall webrtcCall = (WebrtcCall) call;
                webrtcCall.resetScreenShare();
            }
        }
    }
}
```

\
\
<a name="stop-screen-share"></a>

## `stopScreenShare()`

### Description

Stops sharing screen with the remote peer.

### Arguments

- `none`

### Returns

- `N/A`

### Throws

- [`ActionFailedException`](./ActionFailedException) - if stopping screen share fails for any reason.

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    try {
        webrtcCall.stopScreenShare();
    } catch (ActionFailedException e) {
        Log.w("WebRTC", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
    }
}
```

\
\
<a name="has-camera-video"></a>

## `hasCameraVideo()`

### Description

Returns information whether the current WebRTC call has local camera video or not.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Represents whether the WebRTC call has camera
  video. `true` if it does, otherwise `false`.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
boolean hasCameraVideo = webrtcCall.hasCameraVideo();
```

\
\
<a name="has-screen-share"></a>

## `hasScreenShare()`

### Description

Returns information whether the current WebRTC call has local screen share.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Whether the screen is being shared or not

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
boolean hasScreenShare = webrtcCall.hasScreenShare();
```

\
\
<a name="has-remote-camera-video"></a>

## `hasRemoteCameraVideo()`

### Description

Returns information whether the current WebRTC call has remote camera video or not.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Represents whether the WebRTC call has remote
  camera video.
  `true` if it does, otherwise `false`.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
boolean hasRemoteCameraVideo = webrtcCall.hasRemoteCameraVideo();
```

\
\
<a name="has-remote-screen-share"></a>

## `hasRemoteScreenShare()`

### Description

Returns information whether the current WebRTC call has remote screen share.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Whether the remote screen is being shared or
  not

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
boolean hasRemoteScreenShare = webrtcCall.hasRemoteScreenShare();
```

\
\
<a name="local-camera-track"></a>

## `localCameraTrack()`

### Description

Returns video track for local camera video.

### Arguments

- `none`

### Returns

- [`RTCVideoTrack`](./RTCVideoTrack) - Video track representing local camera stream. `null` if there is no local camera
  video.

### Example

```java
private void example() {
    VideoRenderer localCameraVideoRenderer = findViewById(R.id.local_camera_video);
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    RTCVideoTrack localCamera = webrtcCall.localCameraTrack();
    if (localCamera != null) {
        localCamera.addSink(localCameraVideoRenderer);
    }
}
```

\
\
<a name="local-screen-share-track"></a>

## `localScreenShareTrack()`

### Description

Returns video track for local screen share.

### Arguments

- `none`

### Returns

- [`RTCVideoTrack`](./RTCVideoTrack) - Video track representing local screen share stream. `nil` if there is no local
  screen share.

### Example

```java
private void example() {
    VideoRenderer localScreenShareVideoRenderer = findViewById(R.id.local_screen_share_video);
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    RTCVideoTrack localScreenShare = webrtcCall.localScreenShareTrack();
    if (localScreenShare != null) {
        localScreenShare.addSink(localScreenShareVideoRenderer);
    }
}
```

\
\
<a name="remote-camera-track"></a>

## `remoteCameraTrack()`

### Description

Returns video track for remote camera video.

### Arguments

- `none`

### Returns

- [`RTCVideoTrack`](./RTCVideoTrack) - Video track representing remote camera stream. `null` if there is no remote
  camera video.

### Example

```java
private void example() {
    VideoRenderer remoteCameraVideoRenderer = findViewById(R.id.remote_camera_video);
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    RTCVideoTrack remoteCamera = webrtcCall.remoteCameraTrack();
    if (remoteCamera != null) {
        remoteCamera.addSink(remoteCameraVideoRenderer);
    }
}
```

\
\
<a name="remote-screen-share-track"></a>

## `remoteScreenShareTrack()`

### Description

Returns video track for remote screen share.

### Arguments

- `none`

### Returns

- [`RTCVideoTrack`](./RTCVideoTrack) - Video track representing remote screen share stream. `null` if there is no remote

### Example

```java
private void example() {
    VideoRenderer remoteScreenShareVideoRenderer = findViewById(R.id.remote_screen_share_video);
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    RTCVideoTrack remoteScreenShare = webrtcCall.remoteScreenShareTrack();
    if (remoteScreenShare != null) {
        remoteScreenShare.addSink(remoteScreenShareVideoRenderer);
    }
}
```

\
\
<a name="set-camera-orientation"></a>

## `cameraOrientation(cameraOrientation)`

### Description

Change the local camera facing mode. No action will be performed if the current camera facing mode is the same as the
requested one. Default value is [`FRONT`](./CameraOrientation#front).

### Arguments

- `cameraOrientation`: [`VideoOptions.CameraOrientation`](./CameraOrientation) - Camera orientation.

### Returns

- `N/A`

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    webrtcCall.cameraOrientation(VideoOptions.CameraOrientation.BACK);
}
```

\
\
<a name="get-camera-orientation"></a>

## `cameraOrientation()`

### Description

Returns the current camera facing mode.

### Arguments

- `none`

### Returns

- [`VideoOptions.CameraOrientation`](./CameraOrientation) - Camera orientation.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
VideoOptions.CameraOrientation cameraOrientation = webrtcCall.cameraOrientation();
```

\
\
<a name="pause-incoming-video"></a>

## `pauseIncomingVideo()`

### Description

Pauses incoming video media.

### Arguments

- `none`

### Returns

- `N/A`

### Throws

- [`ActionFailedException`](./ActionFailedException) - if a method is called while the call is in the process of
  reconnecting

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    try {
        webrtcCall.pauseIncomingVideo();
    } catch (ActionFailedException e) {
        Log.w("WebRTC", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
    }
}
```

\
\
<a name="resume-incoming-video"></a>

## `resumeIncomingVideo()`

### Description

Resumes incoming video media.

### Arguments

- `none`

### Returns

- `N/A`

### Throws

- [`ActionFailedException`](./ActionFailedException) - if a method is called while the call is in the process of
  reconnecting

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    try {
        webrtcCall.resumeIncomingVideo();
    } catch (ActionFailedException e) {
        Log.w("WebRTC", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
    }
}
```

\
\
<a name="set-remote-network-quality-event-listener"></a>

## `setRemoteNetworkQualityEventListener(remoteNetworkQualityEventListener)`

### Description

Configures event handler for remote participant's network quality events.

### Arguments

- `remoteNetworkQualityEventListener`: [`RemoteNetworkQualityEventListener`](./RemoteNetworkQualityEventListener) -
  Interface that should be implemented in order to handle remote participant's network quality events properly.

### Returns

- `N/A`

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    webrtcCall.setRemoteNetworkQualityEventListener(remoteNetworkQualityChangedEvent -> {
        NetworkQuality networkQuality = remoteNetworkQualityChangedEvent.getNetworkQuality();
        Log.d("WebRTC", String.format("Remote participant's network quality changed to %s (value %s)", networkQuality, networkQuality.getScore()));
    });
}
```

\
\
<a name="get-remote-network-quality-event-listener"></a>

## `getRemoteNetworkQualityEventListener()`

### Description

Returns event handler for remote participant's network quality events.

### Arguments

- `none`

### Returns

- [`RemoteNetworkQualityEventListener`](./RemoteNetworkQualityEventListener) - An interface that should be implemented
  in order to handle remote participant's network quality events properly.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
RemoteNetworkQualityEventListener remoteNetworkQualityEventListener = webrtcCall.getRemoteNetworkQualityEventListener();
```

\
\
<a name="data-channel"></a>

## `dataChannel()`

### Description

Returns the instance of [`DataChannel`](./DataChannel) that should be used to send and receive data during the current
call.

### Arguments

- `none`

### Returns

- [`DataChannel`](./DataChannel) - An instance of `DataChannel` specifically designed for handling actions on data
  channel. `null` if data channel is not enabled in call options.

### Example

```java 
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
DataChannel dataChannel = webrtcCall.dataChannel();
```

\
\
<a name="get-video-filter"></a>

## `getVideoFilter()`

### Description

This method returns the instance of [`VideoFilter`](./VideoFilter) currently in use.

### Arguments

- `none`

### Returns

- [`VideoFilter`](./VideoFilter) - An instance of `VideoFilter`.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
VideoFilter videoFilter = webrtcCall.getVideoFilter();
```

\
\
<a name="set-video-filter"></a>

## `setVideoFilter(videoFilter)`

### Description

This method sets the video filter to be used during the video call. Passing `null` will remove and release any already
existing video filter.

### Arguments

- `videoFilter`: [`VideoFilter`](./VideoFilter) - An instance of `VideoFilter`.

### Returns

- `N/A`

### Example

```java
private void example() {
    VideoFilter videoFilter = createVideoFilter();
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    webrtcCall.setVideoFilter(videoFilter);
}
```

\
\
<a name="clear-video-filter"></a>

## `clearVideoFilter()`

### Description

This convenience method removes the video filter if it is present.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    webrtcCall.clearVideoFilter();
}
```

\
\
<a name="hangup"></a>

## `hangup()`

### Description

Hangs up call.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    webrtcCall.hangup();
}
```
