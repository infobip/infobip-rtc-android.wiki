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

[`Participant`](./Participant) - Value of the `participant` field representing the participant whose network quality has
changed.

### Example

```java
ParticipantNetworkQualityEventListener participantNetworkQualityEventListener = new ParticipantNetworkQualityEventListener() {
    @Override
    public void onParticipantNetworkQualityChanged(ParticipantNetworkQualityChangedEvent participantNetworkQualityChangedEvent) {
        Participant participant = participantNetworkQualityChangedEvent.getParticipant();
    }
}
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

[`NetworkQuality`](./NetworkQuality) - Value of the `networkQuality` field representing the quality of the participant's
network.

### Example

```java
ParticipantNetworkQualityEventListener participantNetworkQualityEventListener = new ParticipantNetworkQualityEventListener() {
    @Override
    public void onParticipantNetworkQualityChanged(ParticipantNetworkQualityChangedEvent participantNetworkQualityChangedEvent) {
        NetworkQuality networkQuality = participantNetworkQualityChangedEvent.getNetworkQuality();
    }
}
```
