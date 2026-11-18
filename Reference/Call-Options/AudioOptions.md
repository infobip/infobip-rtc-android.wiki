- [`static AudioOptions.Builder builder()`](#builder)
- [`AudioQualityMode getAudioQualityMode()`](#get-audio-quality-mode)
- [`AudioProcessingMode getAudioProcessingMode()`](#get-audio-processing-mode)
- [`boolean isDetectTalkingWhileMuted()`](#is-detect-talking-while-muted)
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
<a name="get-audio-processing-mode"></a>

## `getAudioProcessingMode()`

### Description

Getter for the `audioProcessingMode` field.

### Arguments

- `none`

### Returns

- [`AudioOptions.AudioProcessingMode`](./AudioProcessingMode) - Enum value of the `audioProcessingMode` field
  representing whether audio processing (acoustic echo cancellation, noise suppression and automatic gain control) is
  done by the software (WebRTC) or by the device hardware

### Example

```java
AudioOptions audioOptions = AudioOptions.builder().audioProcessingMode(AudioOptions.AudioProcessingMode.HARDWARE).build();
AudioOptions.AudioProcessingMode audioProcessingMode = audioOptions.getAudioProcessingMode();
```

\
\
<a name="is-detect-talking-while-muted"></a>

## `isDetectTalkingWhileMuted()`

### Description

Getter for the `detectTalkingWhileMuted` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Value of the `detectTalkingWhileMuted` field 
  representing  whether microphone activity will be monitored while muted in order to detect talking.

### Example

```java
AudioOptions audioOptions = AudioOptions.builder().detectTalkingWhileMuted(true).build();
boolean detectTalkingWhileMuted = audioOptions.isDetectTalkingWhileMuted();
```

\
\
<a name="builder-class"></a>

## `Builder`

- [`Builder audioQualityMode(AudioOptions.AudioQualityMode audioQualityMode)`](#builder-audio-quality-mode)
- [`Builder audioProcessingMode(AudioOptions.AudioProcessingMode audioProcessingMode)`](#builder-audio-processing-mode)
- [`Builder detectTalkingWhileMuted(boolean detectTalkingWhileMuted)`](#builder-detect-talking-while-muted)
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
<a name="builder-audio-processing-mode"></a>

## `audioProcessingMode(audioProcessingMode)`

### Description

Setter for the `audioProcessingMode` field.

### Arguments

- `audioProcessingMode`: [`AudioOptions.AudioProcessingMode`](./AudioProcessingMode) - Audio processing mode.
  [`AudioProcessingMode.DEFAULT`](./AudioProcessingMode#default) by default.
### Returns

- [`AudioOptions.Builder`](./AudioOptions#builder-class) - Instance of the builder.
### Example

```java
AudioOptions.Builder audioOptionsBuilder = AudioOptions.builder().audioProcessingMode(AudioOptions.AudioProcessingMode.HARDWARE);
```

\
\
<a name="builder-detect-talking-while-muted"></a>

## `detectTalkingWhileMuted(detectTalkingWhileMuted)`

### Description

Setter for the `detectTalkingWhileMuted` field.

### Arguments

- `detectTalkingWhileMuted`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Whether to enable 
  microphone activity monitoring while muted to detect talking. It is `false` by default.

### Returns

- [`AudioOptions.Builder`](./AudioOptions#builder-class) - Instance of the builder.

### Example

```java
AudioOptions.Builder audioOptionsBuilder = AudioOptions.builder().detectTalkingWhileMuted(true);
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
