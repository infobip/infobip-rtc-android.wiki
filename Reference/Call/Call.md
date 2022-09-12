- [`String id()`](#id)
- [`String correlationId()`](#correlation-id)
- [`CallOptions callOptions()`](#call-options)
- [`RecordingOptions recordingOptions()`](#recording-options)
- [`CallStatus status()`](#status)
- [`void hangup()`](#hangup)
- [`void setEventListener(CallEventListener callEventListener)`](#set-event-listener)
- [`CallEventListener getEventListener()`](#get-event-listener)
- [`void setNetworkQualityListener(NetworkQualityListener networkQualityListener)`](#set-network-quality-listener)
- [`void mute(boolean shouldMute)`](#mute)
- [`void sendDTMF(String dtmf) throws ActionFailedException`](#send-dtmf)
- [`void speakerphone(boolean enabled)`](#speakerphone)
- [`boolean muted()`](#muted)
- [`boolean speakerphone()`](#is-speakerphone)
- [`int duration()`](#duration)
- [`Date startTime()`](#start-time)
- [`Date endTime()`](#end-time)
- [`Date establishTime()`](#establish-time)
- [`boolean hasLocalVideo()`](#has-local-video)
- [`boolean hasRemoteVideo()`](#has-remote-video)
- [`void localVideo(boolean localVideo)`](#local-video)
- [`User source()`](#source)
- [`User destination()`](#destination)
- [`void startScreenShare(ScreenCapturer screenCapturer)`](#start-screen-share)
- [`void stopScreenShare()`](#stop-screen-share)
- [`boolean hasScreenShare()`](#has-screen-share)
- [`void cameraOrientation(VideoOptions.CameraOrientation cameraOrientation`](#set-camera-orientation)
- [`VideoOptions.CameraOrientation cameraOrientation()`](#get-camera-orientation)
\
\
<a name="id"></a>

## `id()`

### Description

Returns ID of a call, unique identifier for every call on Infobip RTC platform.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Call ID.

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
Toast.makeText(getApplicationContext(), "Call ID: " + call.id(), Toast.LENGTH_LONG);
```

\
\
<a name="correlation-id"></a>

## `correlationId()`

### Description

Returns unique conversation identifier shared for every call leg included in single conversation.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Correlation ID.

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
Toast.makeText(getApplicationContext(), "Correlation ID: " + call.correlationId(), Toast.LENGTH_LONG);
```

\
\
<a name="call-options"></a>

## `callOptions()`

### Description

Returns call options used to construct a call.

### Arguments

- `none`

### Returns

- [`CallOptions`](./CallOptions) - Call options.

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);
CallOptions callOptions = CallOptions.builder().build();

OutgoingCall call = InfobipRTC.call(callRequest, callOptions);
Toast.makeText(getApplicationContext(), "Call options: " + call.callOptions(), Toast.LENGTH_LONG);
```

\
\
<a name="recording-options"></a>

## `recordingOptions()`

### Description

Returns call recording options indicating whether audio and / or video stream is being recorded.

### Arguments

- `none`

### Returns

- [`RecordingOptions`](./RecordingOptions) - Recording options.

### Example

```java
Call call = InfobipRTC.getActiveCall();
RecordingOptions recordingOptions = call.getRecordingOptions();
Toast.makeText(getApplicationContext(),
    String.format("Call audio stream recorded: %s, video stream recored: %s", recordingOptions.isAudio(), recordingOptions.isVideo()),
    Toast.LENGTH_LONG);
```

\
\
<a name="status"></a>

## `status()`

### Description

Returns current call status.

### Arguments

- `none`

### Returns

- [`CallStatus`](./CallStatus) - Call status.

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
Toast.makeText(getApplicationContext(), "Call status: " + call.status(), Toast.LENGTH_LONG);
```

\
\
<a name="hangup"></a>

## `hangup()`

### Description

Hangs up call, which ends up in both parties receiving hangup event, after the hangup is processed by Infobip WebRTC platform.

### Arguments

- `none`

### Returns

- `none`

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new DefaultCallEventListener() {
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        call.hangup();
    }
});
```

\
\
<a name="set-event-listener"></a>

## `setEventListener(callEventListener)`

### Description

Configures event handler for [`call events`](./Events).

### Arguments

- `callEventListener`: [`CallEventListener`](./CallEventListener) -
Interface with event methods that should be implemented, method per call event to be handled.

### Returns

- `none`

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new CallEventListener() {
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        Toast.makeText(getApplicationContext(), "Established!", Toast.LENGTH_LONG);
    }

    @Override
    public void onHangup(CallHangupEvent callHangupEvent) {
        Toast.makeText(getApplicationContext(), "Hangup!", Toast.LENGTH_LONG);
    }

    @Override
    public void onError(CallErrorEvent callErrorEvent) {
        Toast.makeText(getApplicationContext(), "Error!", Toast.LENGTH_LONG);
    }

    @Override
    public void onRinging(CallRingingEvent callRingingEvent) {
        Toast.makeText(getApplicationContext(), "Ringing!", Toast.LENGTH_LONG);
    }
});
```

\
\
<a name="get-event-listener"></a>

## `getEventListener()`

### Description

Returns event handler for [`call events`](./Events).

### Arguments

- `none`

### Returns

- [`CallEventListener`](./CallEventListener) -
Interface that should be implemented in order to handle call events properly.

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);
OutgoingCall call = InfobipRTC.call(callRequest);
CallEventListener callEventListener = call.getEventListener();
```

\
\
<a name="set-network-quality-listener"></a>

## `setNetworkQualityListener(networkQualityListener)`

### Description

Configures event handler for [`network quality events`](./Events).

### Arguments

- `networkQualityListener`: [`networkQualityListener`](./NetworkQualityListener) -
Interface that should be implemented in order to handle network events properly.

### Returns

- `none`

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);

call.setNetworkQualityListener(new NetworkQualityListener() {
    @Override
    public void onNetworkQualityChanged(NetworkQualityChangedEvent networkQualityChangedEvent) {
        runOnUiThread(() -> {
            NetworkQuality networkQuality = networkQualityChangedEvent.getNetworkQuality();
            Log.d("WebRTC", String.format("Local network quality is: %s (score: %s)", networkQuality, networkQuality.getScore()));
        });
    }

    @Override
    public void onRemoteNetworkQualityChanged(NetworkQualityChangedEvent remoteNetworkQualityChangedEvent) {
        runOnUiThread(() -> {
            NetworkQuality networkQuality = remoteNetworkQualityChangedEvent.getNetworkQuality();
            Log.d("WebRTC", String.format("Remote network quality is: %s (score: %s)", networkQuality, networkQuality.getScore()));
        });
    }
});
```

\
\
<a name="mute"></a>

## `mute(shouldMute)`

### Description

Toggles mute option.

### Arguments

- `shouldMute`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Whether call should be muted after action or not.

### Returns

- `none`

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new DefaultCallEventListener() {
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        call.mute(true);
    }
});
```

\
\
<a name="send-dtmf"></a>

## `sendDTMF(dtmf) throws ActionFailedException`

### Description

Simulates key-press by sending DTMF (Dual-Tone Multi-Frequency) entry.

### Arguments

- `dtmf`: [`String`](https://developer.android.com/reference/java/lang/String) - One of the allowed DTMF characters:
  - digits: `0` to `9`
  - letters: `A` to `D`
  - symbols: `*` and `#`

### Returns

- `none`

### Throws

- [`ActionFailedException`](./ActionFailedException) - if sending DTMF fails for any reason.

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new DefaultCallEventListener() {
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        call.sendDTMF("1");
    }
});
```

\
\
<a name="speakerphone"></a>

## `speakerphone(enabled)`

### Description

Toggles whether sound should be played on the speakerphone or not. When call is started, it is disabled by default.

### Arguments

- `enabled`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Whether sound should be played on the speakerphone or not.

### Returns

- `none`

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new DefaultCallEventListener() {
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        call.speakerphone(true);
    }
});
```

\
\
<a name="muted"></a>

## `muted()`

### Description

Returns information whether audio is muted or not.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Is audio muted

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
String muted = call.muted() ? "muted" : "not muted";
Toast.makeText(getApplicationContext(), "Audio is " + muted , Toast.LENGTH_LONG);
```

\
\
<a name="is-speakerphone"></a>

## `speakerphone()`

### Description

Returns information whether speakerphone is enabled or not.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Is speakerphone on

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
String speakerphoneOn = call.speakerphone() ? "on" : "off";
Toast.makeText(getApplicationContext(), "Speakerphone is " + speakerphoneOn, Toast.LENGTH_LONG);
```

\
\
<a name="duration"></a>

## `duration()`

### Description

Returns call duration in seconds calculated from the time call was established. Initially, duration is `0`.

### Arguments

- `none`

### Returns

- [`int`](https://developer.android.com/reference/java/lang/Integer) - Call duration

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new CallEventListener() {
    @Override
    public void onHangup(CallHangupEvent callHangupEvent) {
        int durationInSeconds = call.duration();
        int seconds = durationInSeconds % 60;
        long minutes = durationInSeconds / 60 % 60;
        long hours = durationInSeconds / 3600;
        String duration = String.format(Locale.getDefault(), "%02d:%02d:%02d", hours, minutes, seconds);
        Toast.makeText(getApplicationContext(), "Duration: " + duration, Toast.LENGTH_LONG);
    }
});
```

\
\
<a name="start-time"></a>

## `startTime()`

### Description

Returns time when the call started (but not yet established). Initially, startTime is `null`.

### Arguments

- `none`

### Returns

- [`Date`](https://developer.android.com/reference/java/util/Date) - Time when the call started

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
Date startTime = call.startTime();
Toast.makeText(getApplicationContext(), "Start time: " + call.startTime(), Toast.LENGTH_LONG).show();
```

\
\
<a name="end-time"></a>

## `endTime()`

### Description

Returns time when the call finished. Initially, endTime is `null`.

### Arguments

- `none`

### Returns

- [`Date`](https://developer.android.com/reference/java/util/Date) - Time when the call finished

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new CallEventListener() {
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        call.hangup();
    }

    @Override
    public void onHangup(CallHangupEvent callHangupEvent) {
        Toast.makeText(getApplicationContext(), "End time: " + call.endTime(), Toast.LENGTH_LONG);
    }
});
```

\
\
<a name="establish-time"></a>

## `establishTime()`

### Description

Returns time when the call was established. Initially, establishTime is `null`.

### Arguments

- `none`

### Returns

- [`Date`](https://developer.android.com/reference/java/util/Date) - Time when the call was established

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new CallEventListener() {
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        Toast.makeText(getApplicationContext(), "Establish time: " + call.establishTime(), Toast.LENGTH_LONG);
    }
});
```

\
\
<a name="has-local-video"></a>

## `hasLocalVideo()`

### Description

Returns information whether the current call has local video or not.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Call has local video

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);
CallOptions callOptions = CallOptions.builder()
                          .video(true)
                          .build();

OutgoingCall call = InfobipRTC.call(callRequest, callOptions);
String hasLocalVideo = call.hasLocalVideo() ? "has" : "doesn't have";
Toast.makeText(getApplicationContext(), "Call " + hasLocalVideo + " local video", Toast.LENGTH_LONG);
```

\
\
<a name="has-remote-video"></a>

## `hasRemoteVideo()`

### Description

Returns information whether the current call has remote video or not.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Call has remote video

### Example

```java
IncomingCallEventListener incomingCallEventListener = new IncomingCallEventListener() {
    @Override
    public void onIncomingCall(IncomingCallEvent incomingCallEvent) {
        IncomingCall incomingCall = incomingCallEvent.getIncomingCall();
        String hasRemoteVideo = incomingCall.hasRemoteVideo() ? "has" : "doesn't have";
        Log.d("WebRTC", "Call " + hasRemoteVideo + " remote video");
    }
};
```

\
\
<a name="local-video"></a>

## `localVideo(localVideo)`

### Description

Toggles whether local video should be enabled or not. For video calls it is enabled by default.

### Arguments

- `localVideo`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Whether local video should be enabled or not.

### Returns

- `none`

### Example

```java
Call call = InfobipRTC.getActiveCall();
call.localVideo(true); // Start sending local video stream to remote peer
```

\
\
<a name="source"></a>

## `source()`

### Description

Returns User who originated call.

### Arguments

- `none`

### Returns

- [`User`](./User) - User who originated call.

### Example

```java
IncomingCallEventListener incomingCallEventListener = new IncomingCallEventListener() {
    @Override
    public void onIncomingCall(IncomingCallEvent incomingCallEvent) {
        IncomingCall incomingCall = incomingCallEvent.getIncomingCall();
        Log.d("WebRTC", incomingCall.destination().getIdentity() + " received incoming call from:  " + incomingCall.source().getIdentity());
    }
};
```

\
\
<a name="destination"></a>

## `destination()`

### Description

Returns destination User which was called.

### Arguments

- `none`

### Returns

- [`User`](./User) - Destination to which call was placed.

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
Toast.makeText(getApplicationContext(), call.source().getIdentity() + " is calling " + call.destination().getIdentity(), Toast.LENGTH_LONG);
```

\
\
<a name="start-screen-share"></a>

## `startScreenShare(ScreenCapturer screenCapturer)`

### Description

Starts sharing screen with the remote peer. Needs to be called after CallEstablishedEvent is received.

### Arguments

- [`ScreenCapturer`](./ScreenCapturer) - Screen capturer used for sharing.

### Returns

- `none`

### Example

```java
public class Foo extends AppCompatActivity {
    private Call call;
    
    @Override
    public void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode != 1) {
            return;
        }

        ScreenCapturer screenCapturer = new ScreenCapturer(resultCode, data);
        
        Call call = InfobipRTC.getActiveCall();
        call.startScreenShare(screenCapturer);
    }

    public void startScreenShare() {
        MediaProjectionManager mediaProjectionManager = (MediaProjectionManager) getApplication().getSystemService(Context.MEDIA_PROJECTION_SERVICE);
        startActivityForResult(mediaProjectionManager.createScreenCaptureIntent(), 1);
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

- `none`

### Example

```java
Call call = InfobipRTC.getActiveCall();
call.stopScreenShare();
```

\
\
<a name="has-screen-share"></a>

## `hasScreenShare()`

### Description

Returns `true` if screen is being shared with remote peer, else `false`.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Whether screen is being shared with remote peer or not

### Example

```java
Call call = InfobipRTC.getActiveCall();
Log.d("WebRTC", String.format("Call %s is sharing screen: %s", call.id(), call.hasScreenShare()));
```

\
\
<a name="set-camera-orientation"></a>

## `cameraOrientation(VideoOptions.CameraOrientation cameraOrientation`

### Description

Change local video orientation.

### Arguments

- `cameraOrientation`: [`VideoOptions.CameraOrientation`](./CameraOrientation) - Camera orientation.

### Returns

- `none`

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);
VideoOptions videoOptions = VideoOptions.builder()
                            .cameraOrientation(VideoOptions.CameraOrientation.FRONT)
                            .build();

CallOptions callOptions = CallOptions.builder()
                          .video(true)
                          .videoOptions(videoOptions)
                          .build();

OutgoingCall call = InfobipRTC.call(callRequest, callOptions);
call.setEventListener(new DefaultCallEventListener() {
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        call.cameraOrientation(VideoOptions.CameraOrientation.BACK);
    }
});
```

\
\
<a name="get-camera-orientation"></a>

## `VideoOptions.CameraOrientation cameraOrientation()`

### Description

Get current camera orientation.

### Arguments

- `none`

### Returns

- [`VideoOptions.CameraOrientation`](./CameraOrientation) - Camera orientation.

### Example

```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

VideoOptions videoOptions = VideoOptions.builder()
                            .cameraOrientation(VideoOptions.CameraOrientation.FRONT)
                            .build();

CallOptions callOptions = CallOptions.builder()
                          .video(true)
                          .videoOptions(videoOptions)
                          .build();

OutgoingCall call = InfobipRTC.call(callRequest, callOptions);
String cameraOrientation = call.cameraOrientation().name();
Toast.makeText(getApplicationContext(), "Camera orientation is " + cameraOrientation, Toast.LENGTH_LONG);
});
```
