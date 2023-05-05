# `extends` [`Call`](./Call)

- [`WebrtcCallOptions options()`](#options)
- [`Map<String, String> customData()`](#custom-data)
- [`void setEventListener(WebrtcCallEventListener webrtcCallEventListener)`](#set-event-listener)
- [`WebrtcCallEventListener getEventListener()`](#get-event-listener)
- [`void cameraVideo(boolean cameraVideo) throws ActionFailedException`](#camera-video)
- [`void startScreenShare(ScreenCapturer screenCapturer) throws ActionFailedException`](#start-screen-share)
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
- [`void pauseIncomingVideo()`](#pause-incoming-video)
- [`void resumeIncomingVideo()`](#resume-incoming-video)
- [`void hangup()`](#hangup)

\
\
<a name="options"></a>

## `options()`

### Description

Returns the call options with which the call was started.

\
\
<a name="custom-data"></a>

## `customData()`

### Description

Getter for the `customData` field

### Arguments

- `none`

### Returns

- [`Map<String, String>`](https://developer.android.com/reference/java/util/Map) - Value of the `customData`

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = infobipRTC.callWebrtc(callWebrtcRequest, webrtcCallOptions);
Toast.makeText(getApplicationContext(), "Custom data: " + webrtcCall.customData(), Toast.LENGTH_LONG);
```

\
\
<a name="set-event-listener"></a>

## `setEventListener(webrtcCallEventListener)`

### Description

Configures event handler for webrtc call events.

### Arguments

- `webrtcCallEventListener`: [`WebrtcCallEventListener`](./WebrtcCallEventListener) - Interface with event methods that should be implemented, method per WebRTC call event to be handled.

### Returns

- `N/A`

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = infobipRTC.callWebrtc(callWebrtcRequest);
viberCall.setEventListener(new DefaultViberCallEventListener())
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

- [`WebrtcCallEventListener`](./WebrtcCallEventListener) - Interface that should be implemented in order to handle WebRTC call events properly.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = infobipRTC.callWebrtc(callWebrtcRequest);
WebrtcCallEventListener webrtcCallEventListener = webrtcCall.getEventListener();
```

\
\
<a name="camera-video"></a>

## `cameraVideo(cameraVideo)`

### Description

Toggles whether camera video should be enabled or not. For video calls it is enabled by default.

### Arguments

- `cameraVideo`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Whether camera video should be enabled or not.

### Returns

- `N/A`

### Throws

- [`ActionFailedException`](./ActionFailedException) - if toggling camera video fails for any reason.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
webrtcCall.cameraVideo(true);
```

\
\
<a name="start-screen-share"></a>

## `startScreenShare(screenCapturer)`

### Description

Starts sharing screen with the remote peer. Needs to be called after CallEstablishedEvent is received.

### Arguments

- [`ScreenCapturer`](./ScreenCapturer) - Screen capturer used for sharing.

### Returns

- `N/A`

### Throws

- [`ActionFailedException`](./ActionFailedException) - if starting screen share fails for any reason.

### Example

```java
public class Foo extends AppCompatActivity {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();

    @Override
    public void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode != 1) {
            return;
        }

        ScreenCapturer screenCapturer = new ScreenCapturer(resultCode, data);
        
        WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
        webrtcCall.startScreenShare(screenCapturer);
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
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
webrtcCall.stopScreenShare();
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

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Represents whether the WebRTC call has camera video.
  `true` if it does, otherwise `false`. 

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
String hasCameraVideo = webrtcCall.hasCameraVideo() ? "has" : "doesn't have";
Toast.makeText(getApplicationContext(), "Call " + hasCameraVideo + " local camera video", Toast.LENGTH_LONG);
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
String hasScreenShare = webrtcCall.hasScreenShare() ? "has" : "doesn't have";
Toast.makeText(getApplicationContext(), "Call " + hasScreenShare + " local screen share", Toast.LENGTH_LONG);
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

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Represents whether the WebRTC call has remote camera video.
  `true` if it does, otherwise `false`.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
String hasRemoteCameraVideo = webrtcCall.hasRemoteCameraVideo() ? "has" : "doesn't have";
Toast.makeText(getApplicationContext(), "Call " + hasRemoteCameraVideo + " remote camera video", Toast.LENGTH_LONG);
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

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Whether the remote screen is being shared or not

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
String hasRemoteScreenShare = webrtcCall.hasScreenShare() ? "has" : "doesn't have";
Toast.makeText(getApplicationContext(), "Call " + hasRemoteScreenShare + " remote screen share", Toast.LENGTH_LONG);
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

- [`RTCVideoTrack`](./RTCVideoTrack) - Video track representing local camera stream. `null` if there is no local camera video.

### Example

```java
String token = obtainToken();
InfobipRTC infobipRTC = InfobipRTC.getInstance();

CallWebrtcRequest callWebrtcRequest = new CallWebrtcRequest(token, getApplicationContext(), "Alice", new DefaultWebrtcCallEventListener());
WebrtcCallOptions webrtcCallOptions = WebrtcCallOptions.builder().video(true).build();
WebrtcCall webrtcCall = infobipRTC.callWebrtc(callWebrtcRequest, webrtcCallOptions);
...
RTCVideoTrack localCamera = webrtcCall.localCameraTrack();
if (localCamera != null) {
    localCamera.addSink(localVideoRenderer);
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

- [`RTCVideoTrack`](./RTCVideoTrack) - Video track representing local screen share stream. `nil` if there is no local screen share.

### Example

```java
String token = obtainToken();
InfobipRTC infobipRTC = InfobipRTC.getInstance();

CallWebrtcRequest callWebrtcRequest = new CallWebrtcRequest(token, getApplicationContext(), "Alice", new DefaultWebrtcCallEventListener());
WebrtcCallOptions webrtcCallOptions = WebrtcCallOptions.builder().video(true).build();
WebrtcCall webrtcCall = infobipRTC.callWebrtc(callWebrtcRequest, webrtcCallOptions);
...
RTCVideoTrack localScreenShare = webrtcCall.localScreenShareTrack();
if (localScreenShare != null) {
    localScreenShare.addSink(localVideoRenderer);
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

- [`RTCVideoTrack`](./RTCVideoTrack) - Video track representing remote camera stream. `null` if there is no remote camera video.

### Example

```java
String token = obtainToken();
InfobipRTC infobipRTC = InfobipRTC.getInstance();

CallWebrtcRequest callWebrtcRequest = new CallWebrtcRequest(token, getApplicationContext(), "Alice", new DefaultWebrtcCallEventListener());
WebrtcCallOptions webrtcCallOptions = WebrtcCallOptions.builder().video(true).build();
WebrtcCall webrtcCall = infobipRTC.callWebrtc(callWebrtcRequest, webrtcCallOptions);
...
RTCVideoTrack remoteCamera = webrtcCall.remoteCameraTrack();
if (remoteCamera != null) {
    remoteCamera.addSink(remoteVideoRenderer);
}
```

\
\
<a name="local-screen-share-track"></a>

## `localScreenShareTrack()`

### Description

Returns video track for remote screen share.

### Arguments

- `none`

### Returns

- [`RTCVideoTrack`](./RTCVideoTrack) - Video track representing remote screen share stream. `null` if there is no remote

### Example

```java
String token = obtainToken();
InfobipRTC infobipRTC = InfobipRTC.getInstance();

CallWebrtcRequest callWebrtcRequest = new CallWebrtcRequest(token, getApplicationContext(), "Alice", new DefaultWebrtcCallEventListener());
WebrtcCallOptions webrtcCallOptions = WebrtcCallOptions.builder().video(true).build();
WebrtcCall webrtcCall = infobipRTC.callWebrtc(callWebrtcRequest, webrtcCallOptions);
...
RTCVideoTrack remoteScreenShare = webrtcCall.remoteScreenShareTrack();
if (remoteScreenShare != null) {
    remoteScreenShare.addSink(remoteVideoRenderer);
}
```

\
\
<a name="set-camera-orientation"></a>

## `cameraOrientation(cameraOrientation)`

### Description

Change the local camera facing mode. No action will be performed if the current camera facing mode is the same as the
requested one. Default is `front`.

### Arguments

- `cameraOrientation`: [`VideoOptions.CameraOrientation`](./CameraOrientation) - Camera orientation.

### Returns

- `N/A`

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
webrtcCall.cameraOrientation(VideoOptions.CameraOrientation.BACK)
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
String cameraOrientation = webrtcCall.cameraOrientation().name();
Toast.makeText(getApplicationContext(), "Camera orientation is " + cameraOrientation, Toast.LENGTH_LONG);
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

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
webrtcCall.pauseIncomingVideo();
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

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
webrtcCall.resumeIncomingVideo();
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
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
webrtcCall.hangup()
```

