- [`void onParticipantNetworkQualityChanged(ParticipantNetworkQualityChangedEvent participantNetworkQualityChangedEvent)`](#on-participant-network-quality-changed)

\
\
<a name="on-participant-network-quality-changed"></a>

## `onParticipantNetworkQualityChanged(participantNetworkQualityChangedEvent)`

### Description

Method that is triggered when participant's network quality has changed.

### Arguments

- `participantNetworkQualityChangedEvent`: [`ParticipantNetworkQualityChangedEvent`](./ParticipantNetworkQualityChangedEvent) -
  Event instance containing the participant whose network quality has changed and the new network quality value.

### Returns

- `N/A`

### Example

```java
ParticipantNetworkQualityEventListener participantNetworkQualityEventListener = new ParticipantNetworkQualityEventListener() {
    @Override
    public void onParticipantNetworkQualityChanged(ParticipantNetworkQualityChangedEvent participantNetworkQualityChangedEvent) {
        Participant participant = participantNetworkQualityChangedEvent.getParticipant();
        NetworkQuality networkQuality = participantNetworkQualityChangedEvent.getNetworkQuality();
        Log.d("WebRTC",String.format("%s's network quality changed to %s (value %s)", participant.getEndpoint().identifier(), networkQuality, networkQuality.getScore()));
    }
}
```