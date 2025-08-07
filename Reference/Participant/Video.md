- [`Boolean getBlind()`](#get-blind)

\
\
<a name="get-blind"></a>

## `getBlind()`

### Description

Getter for the `blind` field.

### Arguments

- `none`

### Returns

- [`Boolean`](https://developer.android.com/reference/java/lang/Boolean) - The value of the `blind` field. Indicates 
  whether the participant is prevented from seeing other participants’ camera videos or screen shares in the conference 
  or room call. The value is `true` if the participant is blinded, otherwise `false`.

### Example

```java

@Override
public void onParticipantJoined(ParticipantJoinedEvent participantJoinedEvent) {
    Participant participant = participantJoinedEvent.getParticipant();
    ParticipantMedia participantMedia = participant.getParticipantMedia();
    Log.d("WebRTC", "Participant blinded: " + participantMedia.getVideo().getBlind());
}
```