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

- [`NetworkQuality`](./NetworkQuality) - The value of the `networkQuality` field, which represents the quality of the
  remote participant's network.

### Example

```java
RemoteNetworkQualityEventListener remoteNetworkQualityEventListener = remoteNetworkQualityChangedEvent -> {
    NetworkQuality networkQuality = remoteNetworkQualityChangedEvent.getNetworkQuality();
};
```
