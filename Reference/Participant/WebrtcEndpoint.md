# `extends` [`Endpoint`](./Endpoint)

- [`String identifier()`](#identifier)
- [`String displayIdentifier()`](#display-identifier)

\
\
<a name="identifier"></a>

## `identifier()`

### Description

Returns the value of the identifier on this endpoint represented by the participant's identity.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Identifier of the participant on this endpoint.

### Example

```java
@Override
public void onParticipantJoined(ParticipantJoinedEvent participantJoinedEvent) {
    Participant participant = participantJoinedEvent.getParticipant();
    Endpoint endpoint = participant.getEndpoint();
    Log.d("WebRTC", "Identifier of the participant on this endpoint: " + endpoint.identifier());
}
```

\
\
<a name="display-identifier"></a>

## `displayIdentifier()`

### Description

Returns the value of the display identifier on this endpoint represented by the participant's display name.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Display identifier of the participant on this endpoint.

### Example

```java
@Override
public void onParticipantJoined(ParticipantJoinedEvent participantJoinedEvent) {
    Participant participant = participantJoinedEvent.getParticipant();
    Endpoint endpoint = participant.getEndpoint();
    Log.d("WebRTC", "Display identifier of the participant on this endpoint: " + endpoint.displayIdentifier());
}
```