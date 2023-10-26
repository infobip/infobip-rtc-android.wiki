- [`void onRemoteNetworkQualityChanged(RemoteNetworkQualityChangedEvent remoteNetworkQualityChangedEvent)`](#on-remote-network-quality-changed)

\
\
<a name="on-remote-network-quality-changed"></a>

## `onRemoteNetworkQualityChanged(remoteNetworkQualityChangedEvent)`

### Description

Method that is triggered when remote participant's network quality has changed.

### Arguments

- `remoteNetworkQualityChangedEvent`: [`RemoteNetworkQualityChangedEvent`](./RemoteNetworkQualityChangedEvent) - Event
  instance containing the new remote network quality value.

### Returns

- `N/A`

### Example

```java
RemoteNetworkQualityEventListener remoteNetworkQualityEventListener = new RemoteNetworkQualityEventListener() {
    @Override
    public void onRemoteNetworkQualityChanged(RemoteNetworkQualityChangedEvent remoteNetworkQualityChangedEvent) {
        NetworkQuality networkQuality = remoteNetworkQualityChangedEvent.getNetworkQuality();
        Log.d("WebRTC",String.format("Remote participant's network quality changed to %s (value %s)", networkQuality, networkQuality.getScore()));
    }
}
```
