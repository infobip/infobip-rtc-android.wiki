- [`void onNetworkQualityChanged(NetworkQualityChangedEvent networkQualityChangedEvent)`](#on-network-quality-changed)

\
\
<a name="on-network-quality-changed"></a>

## `onNetworkQualityChanged(networkQualityChangedEvent)`

### Description

Method that is triggered when the local network quality has changed.

### Arguments

- `networkQualityChangedEvent`: [`NetworkQualityChangedEvent`](./NetworkQualityChangedEvent) - Event instance containing
  the new local network quality value.

### Returns

- `N/A`

### Example

```java
NetworkQualityEventListener networkQualityEventListener = new NetworkQualityEventListener() {
    @Override
    public void onNetworkQualityChanged(NetworkQualityChangedEvent networkQualityChangedEvent) {
        NetworkQuality networkQuality = networkQualityChangedEvent.getNetworkQuality();
        Log.d("WebRTC",String.format("Local network quality changed to %s (value %s)", networkQuality, networkQuality.getScore()));
    }
}
```