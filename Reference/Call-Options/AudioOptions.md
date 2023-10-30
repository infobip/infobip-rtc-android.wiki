- [`static AudioOptions.Builder builder()`](#builder)
- [`AudioQualityMode getAudioQualityMode()`](#get-audio-quality-mode)
- [`static class Builder`](#builder-class)

\
\
<a name="builder"></a>

## `builder()`

### Description

Creates a builder instance used to build a new instance of `AudioOptions`.

### Arguments

- `none`

### Returns

- [`AudioOptions.Builder`](./AudioOptions#builder-class) - Instance of the builder.

### Example

```java
AudioOptions.Builder builder = AudioOptions.builder();
```

\
\
<a name="get-audio-quality-mode"></a>

## `getAudioQualityMode()`

### Description

Getter for the `audioQualityMode` field.

### Arguments

- `none`

### Returns

- [`AudioOptions.AudioQualityMode`](./AudioQualityMode) - Enum value of the `audioQualityMode` field representing how
  data consumption affects audio quality

### Example

```java
AudioOptions audioOptions = AudioOptions.builder().audioQualityMode(AudioOptions.AudioQualityMode.LOW_DATA).build();
AudioOptions.AudioQualityMode audioQualityMode = audioOptions.getAudioQualityMode();
```

\
\
<a name="builder-class"></a>

## `Builder`

- [`Builder audioQualityMode(AudioOptions.AudioQualityMode audioQualityMode)`](#builder-audio-quality-mode)
- [`AudioOptions build()`](#builder-build)

------------------------------------------------------------------------------------------------------------------------

\
\
<a name="builder-audio-quality-mode"></a>

## `audioQualityMode(audioQualityMode)`

### Description

Setter for the `audioQualityMode` field.

### Arguments

- `audioQualityMode`: [`AudioOptions.AudioQualityMode`](./AudioQualityMode) - Audio quality mode. 
  [`AudioQualityMode.AUTO`](./AudioQualityMode#auto) by default.

### Returns

- [`AudioOptions.Builder`](./AudioOptions#builder-class) - Instance of the builder.

### Example

```java
AudioOptions.Builder audioOptionsBuilder = AudioOptions.builder().audioQualityMode(AudioOptions.AudioQualityMode.LOW_DATA);
```

\
\
<a name="builder-build"></a>

## `build()`

### Description

Builds a new instance of the `AudioOptions`.

### Arguments

- `none`

### Returns

- [`AudioOptions`](./AudioOptions) - Instance of the `AudioOptions`.

### Example

```java
AudioOptions.Builder audioOptionsBuilder = AudioOptions.builder();
AudioOptions audioOptions = audioOptionsBuilder.build();
```
