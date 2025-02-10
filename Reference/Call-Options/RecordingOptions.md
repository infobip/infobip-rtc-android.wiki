- [`static RecordingOptions.Builder builder()`](#builder)
- [`RecordingType getRecordingType()`](#get-recording-type)
- [`static class Builder`](#builder-class)

\
\
<a name="builder"></a>

## `builder()`

### Description

Creates a builder instance used to build a new instance of `RecordingOptions`.

### Arguments

- `none`

### Returns

- [`RecordingOptions.Builder`](./RecordingOptions#builder-class) - Instance of the builder.

### Example

```java
RecordingOptions.Builder recordingOptionsBuilder = RecordingOptions.builder();
```

\
\
<a name="get-recording-type"></a>

## `getRecordingType()`

### Description

Getter for the `recordingType` field.

### Arguments

- `none`

### Returns

- [`RecordingType`](./RecordingType) - The value of the `recordingType` field representing recording type preference.

### Example

```java
RecordingOptions recordingOptions = RecordingOptions.builder().recordingType(RecordingType.AUDIO).build();
RecordingType recordingType = recordingOptions.getRecordingType();
```

\
\
<a name="builder-class"></a>

## `Builder`

- [`Builder recordingType(RecordingType recordingType)`](#builder-recording-type)
- [`RecordingOptions build()`](#builder-build)

------------------------------------------------------------------------------------------------------------------------

\
\
<a name="builder-recording-type"></a>

## `recordingType(recordingType)`

### Description

Setter for the `recordingType` field.

### Arguments

- `recordingType`: [`RecordingType`](./RecordingType) - Optional string type literal representing recording type
  preference. Default value is [`UNDEFINED`](./RecordingType#undefined).

### Returns

- [`RecordingOptions.Builder`](./RecordingOptions#builder-class) - Instance of the builder.

### Example

```java
RecordingOptions.Builder recordingOptionsBuilder = RecordingOptions.builder().recordingType(RecordingType.AUDIO);
```

\
\
<a name="builder-build"></a>

## `build()`

### Description

Builds a new instance of the `RecordingOptions`.

### Arguments

- `none`

### Returns

- [`RecordingOptions`](./RecordingOptions) - Instance of the `RecordingOptions`.

### Example

```java
RecordingOptions.Builder recordingOptionsBuilder = RecordingOptions.builder();
RecordingOptions recordingOptions = recordingOptionsBuilder.build();
```
