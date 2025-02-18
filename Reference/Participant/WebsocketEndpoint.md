# `extends` [`Endpoint`](./Endpoint)

- [`String identifier()`](#identifier)
- [`String displayIdentifier()`](#display-identifier)
- [`String getWebsocketEndpointConfigId()`](#get-websocket-endpoint-config-id)

\
\
<a name="identifier"></a>

## `identifier()`

### Description

Returns the value of the identifier on this endpoint represented by the participant's identifier.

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

Returns the value of the display identifier on this endpoint represented by the participant's identifier.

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

\
\
<a name="get-websocket-endpoint-config-id"></a>

## `getWebsocketEndpointConfigId()`

### Description

Getter for the `websocketEndpointConfigId` field.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Value of the `websocketEndpointConfigId` field representing the ID of your websocket endpoint configuration.

### Example

```java
@Override
public void onParticipantJoined(ParticipantJoinedEvent participantJoinedEvent) {
    Participant participant = participantJoinedEvent.getParticipant();
    Endpoint endpoint = participant.getEndpoint();
    if (endpoint instanceof WebsocketEndpoint wsEndpoint) {
        Log.d("WebRTC", "Websocket endpoint config ID: " + wsEndpoint.getWebsocketEndpointConfigId());
    }
}
```