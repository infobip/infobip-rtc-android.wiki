- [`Audio getAudio()`](#get-audio)
- [`Video getVideo()`](#get-video)

\
\
<a name="get-audio"></a>

## `getAudio()`

### Description

Getter for the `audio` field.

### Arguments

- `none`

### Returns

- [`Audio`](./Audio) - The value of the `audio` field, which represents the participant's audio information.

### Example

```java

@Override
public void onParticipantJoined(ParticipantJoinedEvent participantJoinedEvent) {
    Participant participant = participantJoinedEvent.getParticipant();
    ParticipantMedia participantMedia = participant.getParticipantMedia();
    Log.d("WebRTC", "Participant muted: " + participantMedia.getAudio().getMuted());
    Log.d("WebRTC", "Participant deafened: " + participantMedia.getAudio().getDeaf());
    Log.d("WebRTC", "Participant talking: " + participantMedia.getAudio().getTalking());
}
```

\
\
<a name="get-video"></a>

## `getVideo()`

### Description

Getter for the `video` field.

### Arguments

- `none`

### Returns

- [`Video`](./Video) - The value of the `video` field, which represents the participant's video information.

### Example

```java

@Override
public void onParticipantJoined(ParticipantJoinedEvent participantJoinedEvent) {
    Participant participant = participantJoinedEvent.getParticipant();
    ParticipantMedia participantMedia = participant.getParticipantMedia();
    Log.d("WebRTC", "Participant blinded: " + participantMedia.getVideo().getBlind());
}
```