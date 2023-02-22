- [`Boolean getMuted()`](#get-muted)
- [`Boolean getDeaf()`](#get-deaf)
- [`Boolean getTalking()`](#get-talking)

\
\
<a name="get-muted"></a>

## `getMuted()`

### Description

Returns the status of the participant being muted.

### Arguments

- `none`

### Returns

- [`Boolean`](https://developer.android.com/reference/java/lang/Boolean) - Represents if the participant is muted.
  `true` if participant is muted, otherwise `false`.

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

## `Boolean getDeaf()`

### Description

Returns the status of the participant being deafened.

### Arguments

- `none`

### Returns

- [`Boolean`](https://developer.android.com/reference/java/lang/Boolean) - Represents if the participant is deafened.
  `true` if participant is deafened, otherwise `false`.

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

## `Boolean getTalking()`

### Description

Returns the status of the participant talking.

### Arguments

- `none`

### Returns

- [`Boolean`](https://developer.android.com/reference/java/lang/Boolean) - Represents if the participant is talking. 
  `true` if participant is talking, otherwise `false`.

### Example

```java
@Override
public void onParticipantJoined(ParticipantJoinedEvent participantJoinedEvent) {
    Participant participant = participantJoinedEvent.getParticipant();
    ParticipantMedia participantMedia = participant.getParticipantMedia();
    Log.d("WebRTC", "Participant talking: " + participantMedia.getAudio().getTalking());
}
```