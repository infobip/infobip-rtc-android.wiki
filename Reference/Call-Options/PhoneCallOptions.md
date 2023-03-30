# `extends` [`CallOptions`](./CallOptions)

- [`static PhoneCallOptions.Builder builder()`](#builder)
- [`String from`](#from)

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
