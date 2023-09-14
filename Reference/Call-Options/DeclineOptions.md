- [`static DeclineOptions.DeclineOptionsBuilder builder()`](#builder)
- [`boolean isDeclineOnAllDevices()`](#is-decline-on-all-devices)
- [`static class DeclineOptionsBuilder`](#builder-class)

\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates a builder instance used to build a new instance of `DeclineOptions`.

### Arguments

- `none`

### Returns

- [`DeclineOptions.DeclineOptionsBuilder`](./DeclineOptions#builder-class) - Instance of the builder.

### Example

```java
DeclineOptions.DeclineOptionsBuilder declineOptionsBuilder = DeclineOptions.builder();
```

\
\
<a name="is-decline-on-all-devices"></a>

## `isDeclineOnAllDevices()`

### Description

Getter for the `declineOnAllDevices` field. 

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Value of the `declineOnAllDevices` field 
  indicating whether an incoming call should be declined on all devices.

### Example

```java
DeclineOptions declineOptions = DeclineOptions.builder().setDeclineOnAllDevices(true).build();
Log.d("WebRTC", String.format("Incoming call will be declined on all devices: %s", declineOptions.isDeclineOnAllDevices()));
```

\
\
<a name="builder-class"></a>

## `DeclineOptionsBuilder`

- [`DeclineOptionsBuilder setDeclineOnAllDevices(boolean declineOnAllDevices)`](#builder-decline-on-all-devices)
- [`DeclineOptions build()`](#builder-build)

------------------------------------------------------------------------------------------------------------------------

\
\
<a name="builder-decline-on-all-devices"></a>

## `setDeclineOnAllDevices(declineOnAllDevices)`

### Description

Setter for the `declineOnAllDevices` field.

### Arguments

- `declineOnAllDevices`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if an incoming 
  call should be declined on all devices. Disabled by default.

### Returns

- [`DeclineOptions.DeclineOptionsBuilder`](./DeclineOptions#builder-class) - Instance of the builder.

### Example

```java
DeclineOptions.DeclineOptionsBuilder declineOptionsBuilder = DeclineOptions.builder().setDeclineOnAllDevices(true);
```

\
\
<a name="builder-build"></a>

## `build()`

### Description

Builds a new instance of the `DeclineOptions`.

### Arguments

- `none`

### Returns

- [`DeclineOptions`](./DeclineOptions) - Instance of the `DeclineOptions`.

### Example

```java
DeclineOptions.DeclineOptionsBuilder declineOptionsBuilder = DeclineOptions.builder();
DeclineOptions declineOptions = declineOptionsBuilder.build();
```
