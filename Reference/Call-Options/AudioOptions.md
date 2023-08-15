- [`static AudioOptions.Builder builder()`](#builder)
- [`boolean isLowDataMode()`](#is-low-data-mode)

\
\
<a name="builder"></a>

## `builder()`

### Description

Creates builder instance used to build a new instance of `AudioOptions`.

### Arguments

- `none`

### Returns

- [`AudioOptions.Builder`](./AudioOptions) - instance of builder.

### Example

```java
AudioOptions.Builder builder = AudioOptions.builder();
AudioOptions audioOptions = builder.build();
```

\
\
<a name="is-low-data-mode"></a>

## `isLowDataMode()`

### Description

Getter for the `lowDataMode` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Value of the `lowDataMode` field representing whether low data consumption mode for audio has been set. If low data mode is enabled, audio quality will be poorer, as less data will be consumed.

### Example

```java
AudioOptions audioOptions = AudioOptions.builder().lowDataMode(true).build();
boolean isLowDataModeEnabled = audioOptions.isLowDataMode();
```
