# `extends` [`CallOptions`](./CallOptions)

- [`static WhatsAppCallOptions.Builder builder()`](#builder)
- [`static class Builder`](#builder-class)

\
\
<a name="builder"></a>

## `builder()`

### Description

Creates a builder instance used to build a new instance of `WhatsAppCallOptions`.

### Arguments

- `none`

### Returns

- [`WhatsAppCallOptions.Builder`](./WhatsAppCallOptions#builder-class) - Instance of the builder.

### Example

```java
WhatsAppCallOptions.Builder whatsAppCallOptionsBuilder = WhatsAppCallOptions.builder();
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
- [`WhatsAppCallOptions build()`](#builder-build)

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

- [`WhatsAppCallOptions.Builder`](./WhatsAppCallOptions#builder-class) - Instance of the builder.

### Example

```java
WhatsAppCallOptions.Builder whatsAppCallOptionsBuilder = WhatsAppCallOptions.builder().audio(false);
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

- [`WhatsAppCallOptions.Builder`](./WhatsAppCallOptions#builder-class) - Instance of the builder.

### Example

```java
AudioOptions audioOptions = AudioOptions.builder().lowDataMode(true).build();
WhatsAppCallOptions.Builder whatsAppCallOptionsBuilder = WhatsAppCallOptions.builder().audioOptions(audioOptions);
```

\
\
<a name="builder-recording-options"></a>

## `recordingOptions(recordingOptions)`

### Description

Setter for the `recordingOptions` field. WhatsApp calls are audio-only, so use the `AUDIO`, `NO_RECORDING` or
`UNDEFINED` (default) [`RecordingType`](./RecordingType).

### Arguments

- `recordingOptions`: [`RecordingOptions`](./RecordingOptions) - Recording configuration to be used for the call.

### Returns

- [`WhatsAppCallOptions.Builder`](./WhatsAppCallOptions#builder-class) - Instance of the builder.

### Example

```java
RecordingOptions recordingOptions = RecordingOptions.builder().recordingType(RecordingType.AUDIO).build();
WhatsAppCallOptions.Builder whatsAppCallOptionsBuilder = WhatsAppCallOptions.builder().recordingOptions(recordingOptions);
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

- [`WhatsAppCallOptions.Builder`](./WhatsAppCallOptions#builder-class) - Instance of the builder.

### Example

```java
Map<String, String> customData = Map.of("username", "Alice");
WhatsAppCallOptions.Builder whatsAppCallOptionsBuilder = WhatsAppCallOptions.builder().customData(customData);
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

- [`WhatsAppCallOptions.Builder`](./WhatsAppCallOptions#builder-class) - Instance of the builder.

### Example

```java
WhatsAppCallOptions.Builder whatsAppCallOptionsBuilder = WhatsAppCallOptions.builder().autoReconnect(true);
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

- [`WhatsAppCallOptions.Builder`](./WhatsAppCallOptions#builder-class) - Instance of the builder.

### Example

```java
PlatformOptions platformOptions = PlatformOptions.builder().applicationId("my-app-id").build();
WhatsAppCallOptions.Builder whatsAppCallOptionsBuilder = WhatsAppCallOptions.builder().platformOptions(platformOptions);
```

\
\
<a name="builder-build"></a>

## `build()`

### Description

Builds a new instance of the `WhatsAppCallOptions`.

### Arguments

- `none`

### Returns

- [`WhatsAppCallOptions`](./WhatsAppCallOptions) - Instance of the `WhatsAppCallOptions`.

### Example

```java
WhatsAppCallOptions.Builder whatsAppCallOptionsBuilder = WhatsAppCallOptions.builder();
WhatsAppCallOptions whatsAppCallOptions = whatsAppCallOptionsBuilder.build();
```
