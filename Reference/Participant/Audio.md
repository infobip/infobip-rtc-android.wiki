- [`Boolean getMuted()`](#get-muted)
- [`Boolean getDeaf()`](#get-deaf)
- [`Boolean getTalking()`](#get-talking)

\
\
<a name="get-muted"></a>

## `getMuted()`

### Description

Getter for the `muted` field.

### Arguments

- `none`

### Returns

- [`Boolean`](https://developer.android.com/reference/java/lang/Boolean) - The value of the `muted` field, which
  represents whether the participant is muted. The value is `true` if the participant is muted, otherwise `false`.

### Example

```java

@Override
public void onParticipantJoined(ParticipantJoinedEvent participantJoinedEvent) {
    Participant participant = participantJoinedEvent.getParticipant();
    ParticipantMedia participantMedia = participant.getParticipantMedia();
    Log.d("WebRTC", "Participant muted: " + participantMedia.getAudio().getMuted());
}
```

\
\
<a name="get-deaf"></a>

## `getDeaf()`

### Description

Getter for the `deaf` field.

### Arguments

- `none`

### Returns

- [`Boolean`](https://developer.android.com/reference/java/lang/Boolean) - The value of the `deaf` field, which
  represents whether the participant is deafened. The value is `true` if the participant is deafened, otherwise `false`.

### Example

```java

@Override
public void onParticipantJoined(ParticipantJoinedEvent participantJoinedEvent) {
    Participant participant = participantJoinedEvent.getParticipant();
    ParticipantMedia participantMedia = participant.getParticipantMedia();
    Log.d("WebRTC", "Participant deafened: " + participantMedia.getAudio().getDeaf());
}
```

\
\
<a name="get-talking"></a>

## `getTalking()`

### Description

Getter for the `talking` field.

### Arguments

- `none`

### Returns

- [`Boolean`](https://developer.android.com/reference/java/lang/Boolean) - The value of the `talking` field, which
  represents whether the participant is talking. The value is `true` if the participant is talking, otherwise `false`.

### Example

```java

@Override
public void onParticipantJoined(ParticipantJoinedEvent participantJoinedEvent) {
    Participant participant = participantJoinedEvent.getParticipant();
    ParticipantMedia participantMedia = participant.getParticipantMedia();
    Log.d("WebRTC", "Participant talking: " + participantMedia.getAudio().getTalking());
}
```
