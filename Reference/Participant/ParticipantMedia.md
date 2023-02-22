- [`Audio getAudio()`](#get-audio)

\
\
<a name="get-audio"></a>

## `Audio getAudio()`

### Description

Returns the value of the participant's audio information as an [`Audio`](./Audio) object.

### Arguments

- `none`

### Returns

- [`Audio`](./Audio) -
Represents audio information about the participant.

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