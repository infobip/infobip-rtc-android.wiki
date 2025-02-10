- [`Audio getAudio()`](#get-audio)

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
