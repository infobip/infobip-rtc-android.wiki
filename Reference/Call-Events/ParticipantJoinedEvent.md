- [`Participant getParticipant()`](#get-participant)

\
\
<a name="get-participant"></a>

## `getParticipant()`

### Description

Getter for the `participant` field.

### Arguments

- `none`

### Returns

- [`Participant`](./Participant) - The value of the `participant` field, which represents the participant that has
  joined the conference.

### Example

```java
RoomCallEventListener roomCallEventListener = new DefaultRoomCallEventListener() {
    @Override
    public void onParticipantJoined(ParticipantJoinedEvent participantJoinedEvent) {
        Participant participant = participantJoinedEvent.getParticipant();
    }
};
```
