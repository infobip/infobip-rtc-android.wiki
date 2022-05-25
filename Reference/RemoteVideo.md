- [`RemoteVideo(RTCVideoTrack camera, RTCVideoTrack screenShare)`](#remote-video)
- [`RTCVideoTrack getCamera()`](#get-camera)
- [`void setCamera(RTCVideoTrack camera)`](#set-camera)
- [`RTCVideoTrack getScreenShare()`](#get-screen-share)
- [`void setScreenShare(RTCVideoTrack screenShare)`](#set-screen-share)
\
\
<a name="remote-video"></a>

## `RemoteVideo(RTCVideoTrack camera, RTCVideoTrack screenShare)`

### Description

Creates a new instance of `RemoteVideo`.

### Arguments

- `camera`: [`RTCVideoTrack`](./RTCVideoTrack) - Represents participant's camera video track.
- `screenShare`: [`RTCVideoTrack`](./RTCVideoTrack) - Represents participant's screen share track.

### Returns

- `none`

### Example

```java
String token = obtainToken();
CallApplicationRequest callApplicationRequest = new CallApplicationRequest(
    token,
    getApplicationContext(),
    "45g2gql9ay4a2blu55uk1628",
    new DefaultCallEventListener()
);

ApplicationCall applicationCall = InfobipRTC.callApplication(callApplicationRequest);
applicationCall.setEventListener(new ApplicationCallEventListener() {
    @Override
    public void onParticipantCameraVideoAdded(ParticipantCameraVideoAddedEvent participantCameraVideoAddedEvent) {
        RTCVideoTrack camera = participantCameraVideoAddedEvent.getTrack();
        RemoteVideo remoteVideo = new RemoteVideo(camera, null);
    }
});
```

\
\
<a name="get-camera"></a>

## `RTCVideoTrack getCamera()`

### Description

Returns the participant's camera video track.

### Arguments

- `none`

### Returns

- [`RTCVideoTrack`](./RTCVideoTrack) -
Represents the participant's camera video track.

\
\
<a name="set-camera"></a>

## `void setCamera(RTCVideoTrack camera)`

### Description

Sets the participant's camera video track.

### Arguments

- [`RTCVideoTrack`](./RTCVideoTrack) -
Represents the participant's camera video track.

### Returns

- `none`

\
\
<a name="get-screen-share"></a>

## `RTCVideoTrack getScreenShare()`

### Description

Returns the participant's screen share track.

### Arguments

- `none`

### Returns

- [`RTCVideoTrack`](./RTCVideoTrack) -
Represents the participant's screen share track.

\
\
<a name="set-screen-share"></a>

## `void setScreenShare(RTCVideoTrack screenShare)`

### Description

Sets the participant's screen share track.

### Arguments

- [`RTCVideoTrack`](./RTCVideoTrack) -
Represents the participant's screen share track.

### Returns

- `none`
