- [`String id()`](#id)
- [`ApplicationCallOptions options()`](#application-call-options)
- [`Map<String, String> customData()`](#custom-data)
- [`CallStatus status()`](#status)
- [`int duration()`](#duration)
- [`Date startTime()`](#start-time)
- [`Date establishTime()`](#establish-time)
- [`Date endTime()`](#end-time)
- [`String callsConfigurationId()`](#calls-configuration-id)
- [`List<Participant> participants()`](#participants)
- [`Map<String, RemoteVideo> remoteVideos()`](#remote-videos)
- [`void mute(boolean shouldMute) throws ActionFailedException`](#mute)
- [`boolean muted()`](#muted)
- [`void speakerphone(boolean enabled)`](#set-speakerphone)
- [`boolean speakerphone()`](#get-speakerphone)
- [`void sendDTMF(String dtmf) throws ActionFailedException`](#send-dtmf)
- [`void cameraVideo(boolean cameraVideo) throws ActionFailedException`](#camera-video)
- [`boolean hasCameraVideo()`](#has-camera-video)
- [`void startScreenShare(ScreenCapturer screenCapturer) throws ActionFailedException`](#start-screen-share)
- [`void resetScreenShare()`](#reset-screen-share)
- [`void stopScreenShare() throws ActionFailedException`](#stop-screen-share)
- [`boolean hasScreenShare()`](#has-screen-share)
- [`RTCVideoTrack localCameraTrack()`](#local-camera-track)
- [`RTCVideoTrack localScreenShareTrack()`](#local-screen-share-track)
- [`void setEventListener(ApplicationCallEventListener applicationCallEventListener)`](#set-event-listener)
- [`ApplicationCallEventListener getEventListener()`](#get-event-listener)
- [`void cameraOrientation(VideoOptions.CameraOrientation cameraOrientation`](#set-camera-orientation)
- [`VideoOptions.CameraOrientation cameraOrientation()`](#get-camera-orientation)
- [`void pauseIncomingVideo() throws ActionFailedException`](#pause-incoming-video)
- [`void resumeIncomingVideo() throws ActionFailedException`](#resume-incoming-video)
- [`void setNetworkQualityEventListener(NetworkQualityEventListener networkQualityEventListener)`](#set-network-quality-event-listener)
- [`NetworkQualityEventListener getNetworkQualityEventListener()`](#get-network-quality-event-istener)
- [`void setParticipantNetworkQualityEventListener(ParticipantNetworkQualityEventListener participantNetworkQualityEventListener)`](set-participant-network-quality-event-listener)
- [`ParticipantNetworkQualityEventListener getParticipantNetworkQualityEventListener()`](get-participant-network-quality-event-listener)
- [`AudioDeviceManager audioDeviceManager()`](#audio-device-manager)
- [`void audioQualityMode(AudioOptions.AudioQualityMode audioQualityMode)`](#set-audio-quality-mode)
- [`AudioOptions.AudioQualityMode audioQualityMode()`](#get-audio-quality-mode)
- [`DataChannel dataChannel()`](#data-channel)
- [`VideoFilter getVideoFilter()`](#get-video-filter)
- [`void setVideoFilter(VideoFilter videoFilter)`](#set-video-filter)
- [`void clearVideoFilter()`](#clear-video-filter)
- [`void hangup()`](#hangup)
- [`RecordingState getRecordingState()`](#get-recording-state)

\
\
<a name="id"></a>

## `id()`

### Description

Returns a unique call identifier.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Call ID.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
String id = applicationCall.id();
```

\
\
<a name="call-options"></a>

## `options()`

### Description

Returns call options used to construct an application call.

### Arguments

- `none`

### Returns

- [`ApplicationCallOptions`](./ApplicationCallOptions) - Call options.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
ApplicationCallOptions applicationCallOptions = applicationCall.options();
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

- [`Map<String, String>`](https://developer.android.com/reference/java/util/Map) - The value of the `customData`.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
Map<String, String> customData = applicationCall.customData();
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
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
CallStatus callStatus = applicationCall.status();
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
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
int callDuration = applicationCall.duration();
```

\
\
<a name="start-time"></a>

## `startTime()`

### Description

Returns the time when the call started (but was not yet established).

### Arguments

- `none`

### Returns

- [`Date`](https://developer.android.com/reference/java/util/Date) - Time when the call was initiated.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
Date startTime = applicationCall.startTime();
```

\
\
<a name="establish-time"></a>

## `establishTime()`

### Description

Returns the time when the call was established. Initially, establishTime is `null`.

### Arguments

- `none`

### Returns

- [`Date`](https://developer.android.com/reference/java/util/Date) - Time when the call was established.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
Date establishTime = applicationCall.establishTime();
```

\
\
<a name="end-time"></a>

## `endTime()`

### Description

Returns the time when the call finished. Initially, endTime is `null`.

### Arguments

- `none`

### Returns

- [`Date`](https://developer.android.com/reference/java/util/Date) - Time when the call finished

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
Date endTime = applicationCall.endTime();
```

\
\
<a name="calls-configuration-id"></a>

## `callsConfigurationId()`

### Description

Returns a unique Calls Configuration identifier associated with your Calls Configuration logical entity created through
our Calls API.

### Arguments

- `none`

### Returns

[`String`](https://developer.android.com/reference/java/lang/String) - Represents the `Calls Configuration ID` which is
configured using
the [`Calls Configuration API`](https://www.infobip.com/docs/api/channels/voice/calls/calls-configurations).

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
String callsConfigurationId = applicationCall.callsConfigurationId();
```

\
\
<a name="participants"></a>

## `participants()`

### Description

Returns the list of participants currently connected with this application call.

### Arguments

- `none`

### Returns

- [`List<Participant>`](./Participant) - List of participants.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
List<Participant> participants = applicationCall.participants();
```

\
\
<a name="remote-videos"></a>

## `remoteVideos()`

### Description

Returns a list of participant's camera videos and screen shares.

### Arguments

- `none`

### Returns

- [`Map<String, RemoteVideo>`](https://developer.android.com/reference/java/util/Map) - List of participant's camera
  videos and screen shares. Can be accessed by participant identifier.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
Map<String, RemoteVideo> remoteVideos = applicationCall.remoteVideos();
```

\
\
<a name="mute"></a>

## `mute(shouldMute)`

### Description

Toggles mute option.

### Arguments

- `shouldMute`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Whether call should be muted
  after action or not.

### Returns

- `N/A`

### Throws

- [`ActionFailedException`](./ActionFailedException) - if muting fails for any reason.

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
    try {
        applicationCall.mute(true);
    } catch (ActionFailedException e) {
        Log.w("App", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
    }
}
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

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Is audio muted.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
boolean muted = applicationCall.muted();
```

\
\
<a name="set-speakerphone"></a>

## `speakerphone(enabled)`

### Description

Controls whether the audio should be played on the speakerphone. Disabled by default. If disabled, the audio will be
played through the next available audio device based on the priority order.

### Arguments

- `enabled`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Whether sound should be played on
  the speakerphone or not.

### Returns

- `N/A`

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
    applicationCall.speakerphone(true);
}
```

\
\
<a name="get-speakerphone"></a>

## `speakerphone()`

### Description

Returns information whether speakerphone is enabled or not.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Is speakerphone on

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
boolean speakerphone = applicationCall.speakerphone();
```

\
\
<a name="send-dtmf"></a>

## `sendDTMF(dtmf)`

### Description

Simulates key-press by sending DTMF (Dual-Tone Multi-Frequency) entry.

### Arguments

- `dtmf`: [`String`](https://developer.android.com/reference/java/lang/String) - One of the allowed DTMF characters:
    - digits: `0` to `9`
    - letters: `A` to `D`
    - symbols: `*` and `#`

### Returns

- `N/A`

### Throws

- [`ActionFailedException`](./ActionFailedException) - if sending DTMF fails for any reason.

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
    try {
        applicationCall.sendDTMF("1");
    } catch (ActionFailedException e) {
        Log.w("App", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
    }
}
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
    ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
    try {
        applicationCall.cameraVideo(true);
    } catch (ActionFailedException e) {
        Log.w("App", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
    }
}
```

\
\
<a name="has-camera-video"></a>

## `hasCameraVideo()`

### Description

Returns information whether the current application call has camera video or not.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Represents whether the application call has
  camera video. `true` if it does, otherwise `false`.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
boolean hasCameraVideo = applicationCall.hasCameraVideo();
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
        ApplicationCall applicationCall = InfobipRTC.getInstance().getActiveApplicationCall();
        if (applicationCall != null) {
            applicationCall.startScreenShare(screenCapturer);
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
            InfobipRTC infobipRTC = InfobipRTC.getInstance();
            ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
            applicationCall.resetScreenShare();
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
    ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
    try {
        applicationCall.stopScreenShare();
    } catch (ActionFailedException e) {
        Log.w("App", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
    }
}
```

\
\
<a name="has-screen-share"></a>

## `hasScreenShare()`

### Description

Returns `true` if screen is being shared, otherwise else `false`.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Whether screen is being shared or not

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
boolean hasScreenShare = applicationCall.hasScreenShare();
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

- [`RTCVideoTrack`](./RTCVideoTrack) - Represents participant's camera video track.

### Example

```java
private void example() {
    VideoRenderer localCameraVideoRenderer = findViewById(R.id.local_camera_video);
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
    RTCVideoTrack localCamera = applicationCall.localCameraTrack();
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

- [`RTCVideoTrack`](./RTCVideoTrack) - Represents participant's screen share video track.

### Example

```java
private void example() {
    VideoRenderer localScreenShareVideoRenderer = findViewById(R.id.local_screen_share_video);
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
    RTCVideoTrack localScreenShare = applicationCall.localScreenShareTrack();
    if (localScreenShare != null) {
        localScreenShare.addSink(localScreenShareVideoRenderer);
    }
}
```

\
\
<a name="set-event-listener"></a>

## `setEventListener(applicationCallEventListener)`

### Description

Configures event handler for application call events.

### Arguments

- `applicationCallEventListener`: [`ApplicationCallEventListener`](./ApplicationCallEventListener) - Interface with
  event methods that should be implemented, method per application call event to be handled.

### Returns

- `N/A`

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
    applicationCall.setEventListener(new DefaultApplicationCallEventListener() {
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

## `getEventListener()`

### Description

Returns event handler for application call events.

### Arguments

- `none`

### Returns

- [`ApplicationCallEventListener`](./ApplicationCallEventListener) - Interface that should be implemented in order to
  handle application call events properly.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
ApplicationCallEventListener applicationCallEventListener = applicationall.getEventListener();
```

\
\
<a name="set-camera-orientation"></a>

## `cameraOrientation(cameraOrientation)`

### Description

Change local camera orientation.

### Arguments

- `cameraOrientation`: [`VideoOptions.CameraOrientation`](./CameraOrientation) - Camera orientation.

### Returns

- `N/A`

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
    applicationCall.cameraOrientation(VideoOptions.CameraOrientation.BACK);
}
```

\
\
<a name="get-camera-orientation"></a>

## `cameraOrientation()`

### Description

Get current camera orientation.

### Arguments

- `none`

### Returns

- [`VideoOptions.CameraOrientation`](./CameraOrientation) - Camera orientation.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
VideoOptions.CameraOrientation cameraOrientation = applicationCall.cameraOrientation();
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
    ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
    try {
        applicationCall.pauseIncomingVideo();
    } catch (ActionFailedException e) {
        Log.w("App", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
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
    ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
    try {
        applicationCall.resumeIncomingVideo();
    } catch (ActionFailedException e) {
        Log.w("App", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
    }
}
```

\
\
<a name="set-network-quality-event-listener"></a>

## `setNetworkQualityEventListener(networkQualityEventListener)`

### Description

Configures event handler for local network quality events.

### Arguments

- `networkQualityEventListener`: [`NetworkQualityEventListener`](./NetworkQualityEventListener) - Interface that should
  be implemented in order to handle local network quality events properly.

### Returns

- `N/A`

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
    applicationCall.setNetworkQualityEventListener(networkQualityChangedEvent -> {
        NetworkQuality networkQuality = networkQualityChangedEvent.getNetworkQuality();
        Log.i("App", String.format("Local network quality is: %s (score: %s)", networkQuality, networkQuality.getScore()));
    });
}
```

\
\
<a name="get-network-quality-event-listener"></a>

## `getNetworkQualityEventListener()`

### Description

Returns event handler for local network quality events.

### Arguments

- `none`

### Returns

- [`NetworkQualityEventListener`](./NetworkQualityEventListener) - An interface that should be implemented in order to
  handle local network quality events properly.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
NetworkQualityEventListner networkQualityEventListner = applicationCall.getNetworkQualityEventListener();
```

\
\
<a name="set-participant-network-quality-event-listener"></a>

## `setParticipantNetworkQualityEventListener(participantNetworkQualityEventListener)`

### Description

Configures event handler for other participant's network quality events.

### Arguments

- `participantNetworkQualityEventListener`: [`ParticipantNetworkQualityEventListener`](./ParticipantNetworkQualityEventListener) -
  Interface that should be implemented in order to handle other participant's network quality events properly.

### Returns

- `N/A`

### Example

```java
    private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
    applicationCall.setParticipantNetworkQualityEventListener(participantNetworkQualityChangedEvent -> {
        Participant participant = participantNetworkQualityChangedEvent.getParticipant();
        NetworkQuality networkQuality = participantNetworkQualityChangedEvent.getNetworkQuality();
        Log.i("App", String.format("%s's network quality changed to %s (value %s)", participant.getEndpoint().identifier(), networkQuality, networkQuality.getScore()));
    });
}
```

\
\
<a name="get-participant-network-quality-event-listener"></a>

## `getParticipantNetworkQualityEventListener()`

### Description

Returns event handler for other participant's network quality events.

### Arguments

- `none`

### Returns

- [`ParticipantNetworkQualityEventListener`](./ParticipantNetworkQualityEventListener) - An interface that should be
  implemented in order to handle other participant's network quality events properly.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
ParticipantNetworkQualityEventListener participantNetworkQualityEventListener = applicationCall.getParticipantNetworkQualityEventListener();
```

\
\
<a name="audio-device-manager"></a>

## `audioDeviceManager()`

### Description

Returns the instance of [`AudioDeviceManager`](./AudioDeviceManager) that should be used to manage the audio devices in
the current call.

### Arguments

- `none`

### Returns

- [`AudioDeviceManager`](./AudioDeviceManager) - An instance of `AudioDeviceManager` specifically designed for handling
  audio devices.

### Example

```java 
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
AudioDeviceManager audioDeviceManager = applicationCall.audioDeviceManager();
```

\
\
<a name="set-audio-quality-mode"></a>

## `audioQualityMode(audioQualityMode)`

### Description

Sets the audio quality mode to a given enum value.

### Arguments

- `audioQualityMode`: [`AudioOptions.AudioQualityMode`](./AudioQualityMode) - Enum value that corresponds to the audio
  quality mode.

### Returns

- `N/A`

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
    applicationCall.audioQualityMode(AudioOptions.AudioQualityMode.LOW_DATA);
}
```

\
\
<a name="get-audio-quality-mode"></a>

## `audioQualityMode()`

### Description

Returns the audio quality mode that is used during the call.

### Arguments

- `none`

### Returns

- [`AudioQualityMode`](./AudioQualityMode) - Enum value that corresponds to the audio quality mode.

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
    AudioOptions.AudioQualityMode audioQualityMode = applicationCall.audioQualityMode();
}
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
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
DataChannel dataChannel = applicationCall.dataChannel();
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
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
VideoFilter videoFilter = applicationCall.getVideoFilter();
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
    ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
    applicationCall.setVideoFilter(videoFilter);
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
    ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
    applicationCall.clearVideoFilter();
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
    ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
    applicationCall.hangup();
}
```

\
\
<a name="get-recording-state"></a>

## `getRecordingState()`

### Description

Returns the instance of the current [`RecordingState`](./RecordingState).

### Arguments

- `none`

### Returns

- [`RecordingState`](./RecordingState) - An instance of [`RecordingState`](./RecordingState) representing the recording
  state of the currently active call/conference/dialog.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ApplicationCall applicationCall = infobipRTC.getActiveApplicationCall();
RecordingState recordingState = applicationCall.getRecordingState();
```
