- [`void onParticipantNetworkQualityChanged(ParticipantNetworkQualityChangedEvent participantNetworkQualityChangedEvent)`](#on-participant-network-quality-changed)

\
\
<a name="on-participant-network-quality-changed"></a>

## `onParticipantNetworkQualityChanged(participantNetworkQualityChangedEvent)`

### Description

This callback method is triggered when a participant's network quality has changed.

### Arguments

- `participantNetworkQualityChangedEvent`: [`ParticipantNetworkQualityChangedEvent`](./ParticipantNetworkQualityChangedEvent) -
  Event instance containing the participant whose network quality has changed and the new network quality value.

### Returns

- `N/A`

### Example

```java
ParticipantNetworkQualityEventListener participantNetworkQualityEventListener = participantNetworkQualityChangedEvent -> {
    Participant participant = participantNetworkQualityChangedEvent.getParticipant();
    NetworkQuality networkQuality = participantNetworkQualityChangedEvent.getNetworkQuality();
    Log.d("Room", String.format("%s's network quality changed to %s (value %s)", participant.getEndpoint().identifier(), networkQuality, networkQuality.getScore()));
};
```
