- [`Participant getParticipant()`](#get-participant)
- [`NetworkQuality getNetworkQuality()`](#get-network-quality)

\
\
<a name="get-participant"></a>

## `getParticipant()`

### Description

Getter for the `participant` field.

### Arguments

- `none`

### Returns

[`Participant`](./Participant) - The value of the `participant` field, which represents the participant whose network
quality has changed.

### Example

```java
ParticipantNetworkQualityEventListener participantNetworkQualityEventListener = participantNetworkQualityChangedEvent -> {
    Participant participant = participantNetworkQualityChangedEvent.getParticipant();
};
```

\
\
<a name="get-network-quality"></a>

## `getNetworkQuality()`

### Description

Getter for the `networkQuality` field.

### Arguments

- `none`

### Returns

[`NetworkQuality`](./NetworkQuality) - The value of the `networkQuality` field, which represents the quality of the
participant's network.

### Example

```java
ParticipantNetworkQualityEventListener participantNetworkQualityEventListener = participantNetworkQualityChangedEvent -> {
    NetworkQuality networkQuality = participantNetworkQualityChangedEvent.getNetworkQuality();
};
```
