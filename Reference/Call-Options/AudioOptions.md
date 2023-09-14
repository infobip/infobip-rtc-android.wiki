- [`static AudioOptions.Builder builder()`](#builder)
- [`boolean isLowDataMode()`](#is-low-data-mode)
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
<a name="is-low-data-mode"></a>

## `isLowDataMode()`

### Description

Getter for the `lowDataMode` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Value of the `lowDataMode` field indicating  
  whether low data consumption mode for audio is enabled. When enabled, it results in lower audio quality due to reduced 
  data consumption.

### Example

```java
AudioOptions audioOptions = AudioOptions.builder().lowDataMode(true).build();
boolean isLowDataModeEnabled = audioOptions.isLowDataMode();
```

\
\
<a name="builder-class"></a>

## `Builder`

- [`Builder lowDataMode(boolean lowDataMode)`](#builder-low-data-mode)
- [`AudioOptions build()`](#builder-build)

------------------------------------------------------------------------------------------------------------------------

\
\
<a name="builder-low-data-mode"></a>

## `lowDataMode(lowDataMode)`

### Description

Setter for the `lowDataMode` field.

### Arguments

- `lowDataMode`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if low data consumption 
  mode is enabled. Disabled by default.

### Returns

- [`AudioOptions.Builder`](./AudioOptions#builder-class) - Instance of the builder.

### Example

```java
AudioOptions.Builder audioOptionsBuilder = AudioOptions.builder().lowDataMode(true);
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
