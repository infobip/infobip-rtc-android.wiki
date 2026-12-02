# `extends` [`CallOptions`](./CallOptions)

- [`static PhoneCallOptions.Builder builder()`](#builder)
- [`String getFrom()`](#from)
- [`MachineDetectionOptions getMachineDetectionOptions()`](#get-machine-detection-options)
- [`static class Builder`](#builder-class)

\
\
<a name="builder"></a>

## `builder()`

### Description

Creates a builder instance used to build a new instance of `PhoneCallOptions`.

### Arguments

- `none`

### Returns

- [`PhoneCallOptions.Builder`](./PhoneCallOptions#builder-class) - Instance of the builder.

### Example

```java
PhoneCallOptions.Builder phoneCallOptionsBuilder = PhoneCallOptions.builder();
```

\
\
<a name="get-from"></a>

## `getFrom()`

### Description

Getter for the `from` field.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - The value of the `from` field indicating what
  phone
  number should be used when making the call.

### Example

```java
PhoneCallOptions phoneCallOptions = PhoneCallOptions.builder().setFrom("33712345678").build();
String from = phoneCallOptions.getFrom();
```

\
\
<a name="get-machine-detection-options"></a>

## `getMachineDetectionOptions()`

### Description

Getter for the `machineDetectionOptions` field.

### Arguments

- `none`

### Returns

- [`MachineDetectionOptions`](./MachineDetectionOptions) - Value of the `machineDetectionOptions` field containing
  configuration for machine detection during the call.

### Example

```java
MachineDetectionOptions machineDetectionOptions = MachineDetectionOptions.builder().enabled(true).build();
PhoneCallOptions phoneCallOptions = PhoneCallOptions.builder().machineDetectionOptions(machineDetectionOptions).build();
MachineDetectionOptions options = phoneCallOptions.getMachineDetectionOptions();
```

\
\
<a name="builder-class"></a>

## `Builder`

- [`Builder from(String from)`](#builder-from)
- [`Builder audio(boolean audio)`](#builder-audio)
- [`Builder audioOptions(AudioOptions audioOptions)`](#builder-audio-options)
- [`Builder recordingOptions(RecordingOptions recordingOptions)`](#builder-recording-options)
- [`Builder customData(Map<String, String> customData)`](#builder-custom-data)
- [`Builder autoReconnect(boolean autoReconnect)`](#builder-auto-reconnect)
- [`Builder machineDetectionOptions(MachineDetectionOptions machineDetectionOptions)`](#builder-machine-detection-options)
- [`Builder platformOptions(PlatformOptions platformOptions)`](#builder-platform-options)
- [`PhoneCallOptions build()`](#builder-build)

------------------------------------------------------------------------------------------------------------------------

\
\
<a name="builder-from"></a>

## `from(from)`

### Description

Setter for the `from` field.

### Arguments

- `from`: [`String`](https://developer.android.com/reference/java/lang/String) - Phone number used when making the call.

### Returns

- [`PhoneCallOptions.Builder`](./PhoneCallOptions#builder-class) - Instance of the builder.

### Example

```java
PhoneCallOptions.Builder phoneCallOptionsBuilder = PhoneCallOptions.builder().from("33712345678");
```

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

- [`PhoneCallOptions.Builder`](./PhoneCallOptions#builder-class) - Instance of the builder.

### Example

```java
PhoneCallOptions.Builder phoneCallOptionsBuilder = PhoneCallOptions.builder().audio(false);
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

- [`PhoneCallOptions.Builder`](./PhoneCallOptions#builder-class) - Instance of the builder.

### Example

```java
AudioOptions audioOptions = AudioOptions.builder().lowDataMode(true).build();
PhoneCallOptions.Builder phoneCallOptionsBuilder = PhoneCallOptions.builder().audioOptions(audioOptions);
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

- [`PhoneCallOptions.Builder`](./PhoneCallOptions#builder-class) - Instance of the builder.

### Example

```java
RecordingOptions recordingOptions = RecordingOptions.Builder.recordingType(RecordingType.AUDIO).build();
PhoneCallOptions.Builder phoneCallOptionsBuilder = PhoneCallOptions.builder().recordingOptions(recordingOptions);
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

- [`PhoneCallOptions.Builder`](./PhoneCallOptions#builder-class) - Instance of the builder.

### Example

```java
Map<String, String> customData = Map.of("username", "Alice");
PhoneCallOptions.Builder phoneCallOptionsBuilder = PhoneCallOptions.builder().customData(customData);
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

- [`phoneCallOptionsBuilder.Builder`](./phoneCallOptionsBuilder#builder-class) - Instance of the builder.

### Example

```java
PhoneCallOptions.Builder phoneCallOptionsBuilder = PhoneCallOptions.builder().autoReconnect(true);
```

\
\
<a name="builder-machine-detection-options"></a>

## `machineDetectionOptions(machineDetectionOptions)`

### Description

Setter for the `machineDetectionOptions` field.

### Arguments

- `machineDetectionOptions`: [`MachineDetectionOptions`](./MachineDetectionOptions) - Optional configuration for machine
  detection during the call.

### Returns

- [`PhoneCallOptions.Builder`](./PhoneCallOptions#builder-class) - Instance of the builder.

### Example

```java
MachineDetectionOptions machineDetectionOptions = MachineDetectionOptions.builder().enabled(true).build();
PhoneCallOptions.Builder phoneCallOptionsBuilder = PhoneCallOptions.builder().machineDetectionOptions(machineDetectionOptions);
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

- [`PhoneCallOptions.Builder`](./PhoneCallOptions#builder-class) - Instance of the builder.

### Example

```java
PlatformOptions platformOptions = PlatformOptions.builder().applicationId("my-app-id").build();
PhoneCallOptions.Builder phoneCallOptionsBuilder = PhoneCallOptions.builder().platformOptions(platformOptions);
```

\
\
<a name="builder-build"></a>

## `build()`

### Description

Builds a new instance of the `PhoneCallOptions`.

### Arguments

- `none`

### Returns

- [`PhoneCallOptions`](./PhoneCallOptions) - Instance of the `PhoneCallOptions`.

### Example

```java
PhoneCallOptions.Builder phoneCallOptionsBuilder = PhoneCallOptions.builder();
PhoneCallOptions phoneCallOptions = phoneCallOptionsBuilder.build();
```
