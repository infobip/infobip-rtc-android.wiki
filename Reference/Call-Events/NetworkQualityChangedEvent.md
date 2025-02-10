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

- [`NetworkQuality`](./NetworkQuality) - The value of the `networkQuality` field, which represents the quality of the
  local network.

### Example

```java
NetworkQualityEventListener networkQualityEventListener = networkQualityChangedEvent -> {
    NetworkQuality networkQuality = networkQualityChangedEvent.getNetworkQuality();
};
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

- [`CurrentMediaStats`](./CurrentMediaStats) - The value of the `currentMediaStats` field, which contains the summary of
  the current media stats for the active call.

### Example

```java
NetworkQualityEventListener networkQualityEventListener = networkQualityChangedEvent -> {
    CurrentMediaStats currentMediaStats = networkQualityChangedEvent.getCurrentMediaStats();
};
```
