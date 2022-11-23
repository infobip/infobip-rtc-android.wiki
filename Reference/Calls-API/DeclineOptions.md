- [`static DeclineOptions.DeclineOptionsBuilder builder()`](#builder)
- [`boolean isDeclineOnAllDevices()`](#is-decline-on-all-devices)
  \
  \
  <a name="builder"></a>

## `static builder()`

### Description

Creates builder instance used to build a new instance of `DeclineOptions`.

### Arguments

- `none`

### Returns

- [`DeclineOptions.DeclineOptionsBuilder`](./DeclineOptions.md) - instance of builder.

### Example

```java
DeclineOptions.DeclineOptionsBuilder builder = DeclineOptions.builder();
DeclineOptions declineOptions = builder.setDeclineOnAllDevices(true).build(); // The call will be declined on all devices
```

\
\
<a name="is-decline-on-all-devices"></a>

## `isDeclineOnAllDevices()`

### Description

Returns true if an incoming call is going to be declined on all devices, otherwise false.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the call is declined on all devices, otherwise false.

### Example

```java
DeclineOptions declineOptions = DeclineOptions.builder().setDeclineOnAllDevices(true).build();
Log.d("WebRTC", String.format("Incoming call will be declined on all devices: %s", declineOptions.isDeclineOnAllDevices()));
```