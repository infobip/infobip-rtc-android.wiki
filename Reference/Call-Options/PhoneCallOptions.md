# `extends` [`CallOptions`](./CallOptions)

- [`PhoneCallOptions(boolean audio, AudioOptions audioOptions, String from)`](#phone-call-options)
- [`static PhoneCallOptions.Builder builder()`](#builder)
- [`String from`](#from)

\
\
<a name="phone-call-options"></a>

## `PhoneCallOptions(boolean audio, AudioOptions audioOptions, String from)`

### Description

Creates an instance of `PhoneCallOptions`.

### Arguments

- `audio`: [`Bool`](https://developer.android.com/reference/java/lang/Boolean) - Flag indicating whether the local audio should be enabled for the call. Enabled by default.
- `audioOptions`: [`AudioOptions`](./AudioOptions) - Optional audio configuration to be used when making a call.
- `from`: [`String?`](https://developer.android.com/reference/java/lang/String) - Optional value representing a phone number which will be displayed on the called device as the Caller ID when making phone calls via [`callPhone`](./InfobipRTC#callPhone) method.

### Returns

- [`PhoneCallOptions`](./PhoneCallOptions) - Instance of the `PhoneCallOptions`.

### Example

```java
AudioOptions audioOptions = AudioOptions.builder().build();
let phoneCallOptions = PhoneCallOptions(true, audioOptions, "35534431888")
```

\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates builder instance used to build a new instance of `PhoneCallOptions`.

### Arguments

- `none`

### Returns

- [`PhoneCallOptions.Builder`](./PhoneCallOptions) - instance of builder.

### Example

```java
PhoneCallOptions.Builder builder = PhoneCallOptions.builder();
PhoneCallOptions phoneCallOptions = builder.build();
```

\
\
<a name="from"></a>

## `String getFrom()`

### Description

Represents a phone number which will be displayed on the called device as the Caller ID.
