- [`String id()`](#id)
- [`RoomCallOptions options()`](#room-call-options)
- [`CallStatus status()`](#status)
- [`String name()`](#name)
- [`int duration()`](#duration)
- [`Date joinTime()`](#join-time)
- [`Date leaveTime()`](#leave-time)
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
- [`void setEventListener(RoomCallEventListener roomCallEventListener)`](#set-event-listener)
- [`RoomCallEventListener getEventListener()`](#get-event-listener)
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
- [`void leave()`](#leave)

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
RoomCall roomCall = infobipRTC.getActiveRoomCall();
String id = roomCall.id();
```

\
\
<a name="room-call-options"></a>

## `options()`

### Description

Getter for the `options` field.

### Arguments

- `none`

### Returns

- [`RoomCallOptions`](./RoomCallOptions) - The value of the `options` field representing the call options which the room
  is joined with.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
RoomCall roomCall = infobipRTC.getActiveRoomCall();
RoomCallOptions roomCallOptions = roomCall.options();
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

- [`CallStatus`](./CallStatus) - The value of the `status` field representing the status of the call.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
RoomCall roomCall = infobipRTC.getActiveRoomCall();
CallStatus status = roomCall.status();
```

\
\
<a name="name"></a>

## `name()`

### Description

Returns a room name.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - The value of the `name` field representing a
  room name chosen by a room creator.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
RoomCall roomCall = infobipRTC.getActiveRoomCall();
String name = roomCall.name();
```

\
\
<a name="duration"></a>

## `duration()`

### Description

Returns call duration in seconds calculated from the time of joining a room. Initially, duration is `0`.

### Arguments

- `none`

### Returns

- [`int`](https://developer.android.com/reference/java/lang/Integer) - Call duration

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
RoomCall roomCall = infobipRTC.getActiveRoomCall();
int callDuration = roomCall.duration();
```

\
\
<a name="join-time"></a>

## `joinTime()`

### Description

Returns time when the user joined the room. Initially, joinTime is `null`.

### Arguments

- `none`

### Returns

- [`Date`](https://developer.android.com/reference/java/util/Date) - Time when user joined the room

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
RoomCall roomCall = infobipRTC.getActiveRoomCall();
Date joinTime = roomCall.joinTime();
```

\
\
<a name="leave-time"></a>

## `leaveTime()`

### Description

Returns time when the user left the room. Initially, joinTime is `null`.

### Arguments

- `none`

### Returns

- [`Date`](https://developer.android.com/reference/java/util/Date) - Time when user left the room

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
RoomCall roomCall = infobipRTC.getActiveRoomCall();
Date leaveTime = roomCall.leaveTime();
```

\
\
<a name="participants"></a>

## `participants()`

### Description

Returns the list of participants currently present in the room.

### Arguments

- `none`

### Returns

- [`List<Participant>`](./Participant) - List of participants.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
RoomCall roomCall = infobipRTC.getActiveRoomCall();
List<Participant> participants = roomCall.participants();
```

\
\
<a name="remote-videos"></a>

## `remoteVideos()`

### Description

Returns a map of other participants' videos who currently have their video(s) enabled in the room.

### Arguments

- `none`

### Returns

- [`Map<String, RemoteVideo>`](https://developer.android.com/reference/java/util/Map) - Map that contains remote videos
  as values and participants' identifiers as keys.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
RoomCall roomCall = infobipRTC.getActiveRoomCall();
Map<String, RemoteVideo> remoteVideos = roomCall.remoteVideos();
```

\
\
<a name="mute"></a>

## `mute(shouldMute)`

### Description

Controls whether the user's audio in the room call should be muted after this action. Disabled by default.

### Arguments

- `shouldMute`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the audio should be
  muted, otherwise `false`.

### Returns

- `N/A`

### Throws

- [`ActionFailedException`](./ActionFailedException) - if muting fails for any reason.

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    try {
        roomCall.mute(true);
    } catch (ActionFailedException e) {
        Log.w("Room", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
    }
}
```

\
\
<a name="muted"></a>

## `muted()`

### Description

Returns information whether the user's audio in the room is muted.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - true` if the audio is muted, otherwise `
  false`.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
RoomCall roomCall = infobipRTC.getActiveRoomCall();
boolean muted = roomCall.muted();
```

\
\
<a name="set-speakerphone"></a>

## `speakerphone(enabled)`

### Description

Controls whether the audio should be played on the speakerphone. Disabled by default. If disabled, the audio will be
played through the next available audio device based on the priority order.

### Arguments

- `enabled`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the audio should be
  played on speakerphone, otherwise `false`.

### Returns

- `N/A`

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    roomCall.speakerphone(true);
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

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the speakerphone is enabled,
  otherwise `false`.
-

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
RoomCall roomCall = infobipRTC.getActiveRoomCall();
boolean speakerphone = roomCall.speakerphone();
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
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    try {
        roomCall.sendDTMF("7");
    } catch (ActionFailedException e) {
        Log.w("Room", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
    }
}
```

\
\
<a name="camera-video"></a>

## `cameraVideo(cameraVideo)`

### Description

Controls whether the local camera video should be enabled.

### Arguments

- `cameraVideo`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Whether camera video should be
  enabled or not.

### Returns

- `N/A`

### Throws

- [`ActionFailedException`](./ActionFailedException) - `true` if local camera video should be enabled,
  otherwise `false`.

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    try {
        roomCall.cameraVideo(true);
    } catch (ActionFailedException e) {
        Log.w("Room", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
    }
}
```

\
\
<a name="has-camera-video"></a>

## `hasCameraVideo()`

### Description

Returns information whether the user has local camera video enabled.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the user has local camera video
  enabled, otherwise`false`.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
RoomCall roomCall = infobipRTC.getActiveRoomCall();
boolean hasCameraVideo = roomCall.hasCameraVideo();
```

\
\
<a name="start-screen-share"></a>

## `startScreenShare(screenCapturer)`

### Description

Starts sharing screen with the active room call. Needs to be called after RoomJoinedEvent is received.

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
        RoomCall roomCall = InfobipRTC.getInstance().getActiveRoomCall();
        if (roomCall != null) {
            roomCall.startScreenShare(screenCapturer);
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
            RoomCall roomCall = infobipRTC.getActiveRoomCall();
            roomCall.resetScreenShare();
        }
    }
}
```

\
\
<a name="stop-screen-share"></a>

## `stopScreenShare()`

### Description

Stops sharing screen with the room.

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
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    try {
        roomCall.stopScreenShare();
    } catch (ActionFailedException e) {
        Log.w("Room", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
    }
}
```

\
\
<a name="has-screen-share"></a>

## `hasScreenShare()`

### Description

Returns information whether the user has local screen share video enabled.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the user has local screen share
  video enabled, otherwise`false`.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
RoomCall roomCall = infobipRTC.getActiveRoomCall();
boolean hasScreenShare = roomCall.hasScreenShare();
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
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    RTCVideoTrack localCamera = roomCall.localCameraTrack();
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

- [`RTCVideoTrack`](./RTCVideoTrack) - Video track representing local screen share stream. `null` if there is no local
  screen share.

### Example

```java
private void example() {
    VideoRenderer localScreenShareVideoRenderer = findViewById(R.id.local_screen_share_video);
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    RTCVideoTrack localScreenShare = roomCall.localScreenShareTrack();
    if (localScreenShare != null) {
        localScreenShare.addSink(localScreenShareVideoRenderer);
    }
}
```

\
\
<a name="set-event-listener"></a>

## `setEventListener(roomCallEventListener)`

### Description

Configures event handler for room call events.

### Arguments

- `roomCallEventListener`: [`RoomCallEventListener`](./RoomCallEventListener) - Interface with event methods that should
  be implemented, method per room call event to be handled.

### Returns

- `N/A`

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    roomCall.setEventListener(new DefaultRoomCallEventListener() {
        @Override
        public void onRoomJoined(RoomJoinedEvent roomJoinedEvent) {
            Toast.makeText(getApplicationContext(), "Room joined!", Toast.LENGTH_LONG);
        }

        @Override
        public void onParticipantJoined(ParticipantJoinedEvent participantJoinedEvent) {
            Toast.makeText(getApplicationContext(), "Participant joined!", Toast.LENGTH_LONG);
        }

        @Override
        public void onParticipantLeft(ParticipantLeftEvent participantLeftEvent) {
            Toast.makeText(getApplicationContext(), "Participant left!", Toast.LENGTH_LONG);
        }

        @Override
        public void onRoomLeft(RoomLeftEvent roomLeftEvent) {
            Toast.makeText(getApplicationContext(), "Room left!", Toast.LENGTH_LONG);
        }
    });
}
```

\
\
<a name="get-event-listener"></a>

## `getEventListener()`

### Description

Returns event handler for room call events.

### Arguments

- `none`

### Returns

- [`RoomCallEventListener`](./RoomCallEventListener) - Interface that should be implemented in order to handle room call
  events properly.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
RoomCall roomCall = infobipRTC.getActiveRoomCall();
RoomCallEventListener roomCallEventListener = roomCall.getEventListener();
```

\
\
<a name="set-camera-orientation"></a>

## `cameraOrientation(cameraOrientation)`

### Description

Change the local camera facing mode. No action will be performed if the current camera facing mode is the same as the
requested one. Default value is [`FRONT`](./CameraOrientation#front).

### Arguments

- `none`: [`VideoOptions.CameraOrientation`](./CameraOrientation) - Camera facing mode.

### Returns

- `N/A`

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    roomCall.cameraOrientation(VideoOptions.CameraOrientation.BACK);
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

- [`VideoOptions.CameraOrientation`](./CameraOrientation) - Camera facing mode.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
RoomCall roomCall = infobipRTC.getActiveRoomCall();
VideoOptions.CameraOrientation cameraOrientation = roomCall.cameraOrientation();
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
  reconnecting.

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    try {
        roomCall.pauseIncomingVideo();
    } catch (ActionFailedException e) {
        Log.w("Room", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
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
  reconnecting.

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    try {
        roomCall.resumeIncomingVideo();
    } catch (ActionFailedException e) {
        Log.w("Room", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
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

- `networkQualityEventListener`: [`networkQualityEventListener`](./NetworkQualityEventListener) - Interface that should
  be implemented in order to handle local network quality events properly.

### Returns

- `N/A`

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    roomCall.setNetworkQualityEventListener(networkQualityChangedEvent -> {
        NetworkQuality networkQuality = networkQualityChangedEvent.getNetworkQuality();
        Log.i("Room", String.format("Local network quality is: %s (score: %s)", networkQuality, networkQuality.getScore()));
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

- [`NetworkQualityEventListener`](./NetworkQualityEventListener) - Interface that should be implemented in order to
  handle local network quality events properly.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
RoomCall roomCall = infobipRTC.getActiveRoomCall();
NetworkQualityEventListner networkQualityEventListner = roomCall.getNetworkQualityEventListener();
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
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    roomCall.setParticipantNetworkQualityEventListener(participantNetworkQualityChangedEvent -> {
        Participant participant = participantNetworkQualityChangedEvent.getParticipant();
        NetworkQuality networkQuality = participantNetworkQualityChangedEvent.getNetworkQuality();
        Log.i("Room", String.format("%s's network quality changed to %s (value %s)", participant.getEndpoint().identifier(), networkQuality, networkQuality.getScore()));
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
RoomCall roomCall = infobipRTC.getActiveRoomCall();
ParticipantNetworkQualityEventListener participantNetworkQualityEventListener = roomCall.getParticipantNetworkQualityEventListener();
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
RoomCall roomCall = infobipRTC.getActiveRoomCall();
AudioDeviceManager audioDeviceManager = roomCall.audioDeviceManager();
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
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    roomCall.audioQualityMode(AudioOptions.AudioQualityMode.LOW_DATA);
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
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    AudioOptions.AudioQualityMode audioQualityMode = roomCall.audioQualityMode();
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
RoomCall roomCall = infobipRTC.getActiveRoomCall();
DataChannel dataChannel = roomCall.dataChannel();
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
RoomCall roomCall = infobipRTC.getActiveRoomCall();
VideoFilter videoFilter = roomCall.getVideoFilter();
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
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    roomCall.setVideoFilter(videoFilter);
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
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    roomCall.clearVideoFilter();
}
```

\
\
<a name="leave"></a>

## `leave()`

### Description

Leaves the room, which results in the following events:

- user who left the room receives the [`RoomLeftEvent`](./RoomLeftEvent)
- all the other participants who remained in the room receive the [`ParticipantLeftEvent`](./ParticipantLeftEvent)
  referencing the participant who left the room

### Arguments

- `none`

### Returns

- `N/A`

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    roomCall.leave();
}
```
