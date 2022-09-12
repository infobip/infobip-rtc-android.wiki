- [`ParticipantCameraVideoAddedEvent(Participant participant, RTCVideoTrack track)`](#participant-camera-video-added-event)
- [`Participant getParticipant()`](#get-participant)
- [`RTCVideoTrack getTrack()`](#get-track)
\
\
<a name="participant-camera-video-added-event"></a>

## `ParticipantCameraVideoAddedEvent(Participant participant, RTCVideoTrack track)`

### Description

Creates a new instance of `ParticipantCameraVideoAddedEvent` which contains data about the added remote camera video and which
specific participant added it.

### Arguments

- `participant`: [`Participant`](./Participant) - Represents the participant that turned on their camera video.
- `track`: [`RTCVideoTrack`](./RTCVideoTrack) - Represents the participant's camera video track that was added.

### Returns

- `none`

\
\
<a name="get-participant"></a>

## `Participant getParticipant()`

### Description

Returns the participant that turned on their camera video.

### Arguments

- `none`

### Returns

- [`Participant`](./Participant) - Represents the participant that turned on their camera video.

\
\
<a name="get-track"></a>

## `RTCVideoTrack getTrack()`

### Description

Returns the participant's camera video track that was added.

### Arguments

- `none`

### Returns

- [`RTCVideoTrack`](./RTCVideoTrack) - Represents the participant's camera video track that was added.
