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

- [`Participant`](./Participant) - The value of the `participant` field, which represents the participant whose role has changed.

### Example

```java
ApplicationCallEventListener applicationCallEventListener = new DefaultApplicationCallEventListener() {
    @Override
    public void onParticipantRoleChanged(ParticipantRoleChangedEvent participantRoleChangedEvent) {
        Participant participant = participantRoleChangedEvent.getParticipant();
    }
};
```
