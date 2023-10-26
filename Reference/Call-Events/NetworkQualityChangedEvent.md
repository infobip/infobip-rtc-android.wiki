- [`NetworkQuality getNetworkQuality()`](#get-network-quality)
- [`CurrentMediaStats getCurrentMediaStats()`](#get-current-media-stats)

\
\
<a name="get-network-quality"></a>

## `getNetworkQuality()`

### Description

Getter for the `networkQuality` field.

### Arguments

- `none`

### Returns

[`NetworkQuality`](./NetworkQuality) - Value of the `networkQuality` field representing the quality of local network.

### Example

```java
NetworkQualityEventListener networkQualityEventListener = new NetworkQualityEventListener() {
    @Override
    public void onNetworkQualityChanged(NetworkQualityChangedEvent networkQualityChangedEvent) {
        NetworkQuality networkQuality = networkQualityChangedEvent.getNetworkQuality();
    }
}
```

\
\
<a name="get-current-media-stats"></a>

## `getCurrentMediaStats()`

### Description

Getter for the `currentMediaStats` field.

### Arguments

- `none`

### Returns

- [`CurrentMediaStats`](./TotalMediaStats) - Value of the `currentMediaStats` field containing the summary of the
  current media stats for the active call.

### Example

```java
NetworkQualityEventListener networkQualityEventListener = new NetworkQualityEventListener() {
    @Override
    public void onNetworkQualityChanged(NetworkQualityChangedEvent networkQualityChangedEvent) {
        CurrentMediaStats currentMediaStats = networkQualityChangedEvent.getCurrentMediaStats();
    }
}
```
