- [`ParticipantScreenShareAddedEvent(Participant participant, RTCVideoTrack track)`](#participant-screen-share-added-event)
- [`Participant getParticipant()`](#get-participant)
- [`RTCVideoTrack getTrack()`](#get-track)
\
\
<a name="participant-screen-share-added-event"></a>

## `ParticipantScreenShareAddedEvent(Participant participant, RTCVideoTrack track)`

### Description

Creates a new instance of `ParticipantScreenShareAddedEvent` which contains data about the added remote screenshare video
and which specific participant added it.

### Arguments

- `participant`: [`Participant`](./Participant) - Represents the participant that turned on their screenshare video.
- `track`: [`RTCVideoTrack`](./RTCVideoTrack) - Represents the participant's screenshare video track that was added.

### Returns

- `none`

\
\
<a name="get-participant"></a>

## `Participant getParticipant()`

### Description

Returns the participant that turned on their screenshare video.

### Arguments

- `none`

### Returns

- [`Participant`](./Participant) - Represents the participant that turned on their screenshare video.

\
\
<a name="get-track"></a>

## `RTCVideoTrack getTrack()`

### Description

Returns the participant's screenshare video track that was added.

### Arguments

- `none`

### Returns

- [`RTCVideoTrack`](./RTCVideoTrack) - Represents the participant's screenshare video track that was added.
