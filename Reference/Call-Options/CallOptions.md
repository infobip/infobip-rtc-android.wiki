- [`static CallOptions.Builder builder()`](#builder)
- [`boolean isAudio()`](#is-audio)
- [`AudioOptions getAudioOptions()`](#get-audio-options)

\
\
<a name="builder"></a>

## `static builder()`

### Description

Creates builder instance used to build a new instance of `CallOptions`.

### Arguments

- `none`

### Returns

- [`CallOptions.Builder`](./CallOptions) - instance of builder.

### Example

```java
CallOptions.Builder builder = CallOptions.builder();
CallOptions callOptions = builder.build();
```

\
\
<a name="is-audio"></a>

## `boolean isAudio()`

### Description

Getter for `audio` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - value of `audio` field.

### Example

```java
boolean audio = CallOptions.builder().audio(true).build().isAudio();
```

\
\
<a name="get-audio-options"></a>

## `AudioOptions getAudioOptions()`

### Description

Getter for `audioOptions` field.

### Arguments

- `none`

### Returns

- [`AudioOptions`](./AudioOptions) - value of `audioOptions` field.

### Example

```java
AudioOptions audioOptions = AudioOptions.builder().build();
AudioOptions audioOptions = CallOptions.builder().audioOptions(audioOptions).build().getAudioOptions();
```
