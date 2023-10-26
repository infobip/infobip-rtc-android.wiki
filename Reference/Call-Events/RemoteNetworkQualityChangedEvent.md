- [`NetworkQuality getNetworkQuality()`](#get-network-quality)

\
\
<a name="get-network-quality"></a>

## `getNetworkQuality()`

### Description

Getter for the `networkQuality` field.

### Arguments

- `none`

### Returns

[`NetworkQuality`](./NetworkQuality) - Value of the `networkQuality` field representing the quality of the remote
participant's network.

### Example

```java
RemoteNetworkQualityEventListener remoteNetworkQualityEventListener = new RemoteNetworkQualityEventListener() {
    @Override
    public void onRemoteNetworkQualityChanged(RemoteNetworkQualityChangedEvent remoteNetworkQualityChangedEvent) {
        NetworkQuality networkQuality = remoteNetworkQualityChangedEvent.getNetworkQuality();
    }
}
```
