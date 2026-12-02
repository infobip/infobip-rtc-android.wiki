# `extends` [`CallOptions`](./CallOptions)

- [`static ViberCallOptions.Builder builder()`](#builder)
- [`static class Builder`](#builder-class)

\
\
<a name="builder"></a>

## `builder()`

### Description

Creates a builder instance used to build a new instance of `ViberCallOptions`.

### Arguments

- `none`

### Returns

- [`ViberCallOptions.Builder`](./ViberCallOptions#builder-class) - Instance of the builder.

### Example

```java
ViberCallOptions.Builder viberCallOptionsBuilder = ViberCallOptions.builder();
```

\
\
<a name="builder-class"></a>

## `Builder`

- [`Builder audio(boolean audio)`](#builder-audio)
- [`Builder audioOptions(AudioOptions audioOptions)`](#builder-audio-options)
- [`Builder recordingOptions(RecordingOptions recordingOptions)`](#builder-recording-options)
- [`Builder customData(Map<String, String> customData)`](#builder-custom-data)
- [`Builder autoReconnect(boolean autoReconnect)`](#builder-auto-reconnect)
- [`Builder platformOptions(PlatformOptions platformOptions)`](#builder-platform-options)
- [`ViberCallOptions build()`](#builder-build)

------------------------------------------------------------------------------------------------------------------------

\
\
<a name="builder-audio"></a>

## `audio(audio)`

### Description

Setter for the `audio` field.

### Arguments

- `audio`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the local audio should be
  enabled. Enabled by default.

### Returns

- [`ViberCallOptions.Builder`](./ViberCallOptions#builder-class) - Instance of the builder.

### Example

```java
ViberCallOptions.Builder viberCallOptionsBuilder = ViberCallOptions.builder().audio(false);
```

\
\
<a name="builder-audio-options"></a>

## `audioOptions(audioOptions)`

### Description

Setter for the `audioOptions` field.

### Arguments

- `audioOptions`: [`AudioOptions`](./AudioOptions) - Configuration used for the audio in the call.

### Returns

- [`ViberCallOptions.Builder`](./ViberCallOptions#builder-class) - Instance of the builder.

### Example

```java
AudioOptions audioOptions = AudioOptions.builder().lowDataMode(true).build();
ViberCallOptions.Builder viberCallOptionsBuilder = ViberCallOptions.builder().audioOptions(audioOptions);
```

\
\
<a name="builder-recording-options"></a>

## `recordingOptions(recordingOptions)`

### Description

Setter for the `recordingOptions` field.

### Arguments

- `recordingOptions`: [`RecordingOptions`](./RecordingOptions) - Recording configuration to be used for the call.

### Returns

- [`ViberCallOptions.Builder`](./ViberCallOptions#builder-class) - Instance of the builder.

### Example

```java
RecordingOptions recordingOptions = RecordingOptions.Builder.recordingType(RecordingType.AUDIO).build();
ViberCallOptions.Builder viberCallOptionsBuilder = ViberCallOptions.builder().recordingOptions(recordingOptions);
```

\
\
<a name="builder-custom-data"></a>

## `customData(customData)`

### Description

Setter for the `customData` field.

### Arguments

- `customData`: [`Map<String, String>`](https://developer.android.com/reference/java/util/Map) - Object containing
  custom additional information related to the outgoing call. Empty by default.

### Returns

- [`ViberCallOptions.Builder`](./ViberCallOptions#builder-class) - Instance of the builder.

### Example

```java
Map<String, String> customData = Map.of("username", "Alice");
ViberCallOptions.Builder viberCallOptionsBuilder = ViberCallOptions.builder().customData(customData);
```

\
\
<a name="builder-auto-reconnect"></a>

## `autoReconnect(autoReconnect)`

### Description

Setter for the `autoReconnect` field.

### Arguments

- `autoReconnect`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the automatic call
  reconnect should be enabled. Disabled by default.

### Returns

- [`ViberCallOptions.Builder`](./ViberCallOptions#builder-class) - Instance of the builder.

### Example

```java
ViberCallOptions.Builder viberCallOptionsBuilder = ViberCallOptions.builder().autoReconnect(true);
```

\
\
<a name="builder-platform-options"></a>

## `platformOptions(platformOptions)`

### Description

Setter for the `platformOptions` field.

### Arguments

- `platformOptions`: [`PlatformOptions`](./PlatformOptions) - Configuration of the
  [application and entity](https://www.infobip.com/docs/cpaas-x/application-and-entity-management)
  that the call should be associated with. Default value is `PlatformOptions.builder().build()`.
  Cannot be null.

### Returns

- [`ViberCallOptions.Builder`](./ViberCallOptions#builder-class) - Instance of the builder.

### Example

```java
PlatformOptions platformOptions = PlatformOptions.builder().applicationId("my-app-id").build();
ViberCallOptions.Builder viberCallOptionsBuilder = ViberCallOptions.builder().platformOptions(platformOptions);
```

\
\
<a name="builder-build"></a>

## `build()`

### Description

Builds a new instance of the `ViberCallOptions`.

### Arguments

- `none`

### Returns

- [`ViberCallOptions`](./ViberCallOptions) - Instance of the `ViberCallOptions`.

### Example

```java
ViberCallOptions.Builder viberCallOptionsBuilder = ViberCallOptions.builder();
ViberCallOptions viberCallOptions = viberCallOptionsBuilder.build();
```
