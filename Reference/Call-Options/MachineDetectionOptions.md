- [`static MachineDetectionOptions.Builder builder()`](#builder)
- [`boolean isEnabled()`](#is-enabled)
- [`double getDetectionTime()`](#get-detection-time)
- [`static class Builder`](#builder-class)

\
\
<a name="builder"></a>

## `builder()`

### Description

Creates a builder instance used to build a new instance of `MachineDetectionOptions`.

### Arguments

- `none`

### Returns

- [`MachineDetectionOptions.Builder`](./MachineDetectionOptions#builder-class) - Instance of the builder.

### Example

```java
MachineDetectionOptions.Builder machineDetectionOptionsBuilder = MachineDetectionOptions.builder();
```

\
\
<a name="is-enabled"></a>

## `isEnabled()`

### Description

Getter for the `enabled` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Value of the `enabled` field indicating
  whether machine detection is enabled for the call.

### Example

```java
MachineDetectionOptions machineDetectionOptions = MachineDetectionOptions.builder().enabled(true).build();
boolean enabled = machineDetectionOptions.isEnabled();
```

\
\
<a name="get-detection-time"></a>

## `getDetectionTime()`

### Description

Getter for the `detectionTime` field.

### Arguments

- `none`

### Returns

- [`double`](https://developer.android.com/reference/java/lang/Double) - Value of the `detectionTime` field indicating
  the duration in seconds for which machine detection will run.

### Example

```java
MachineDetectionOptions machineDetectionOptions = MachineDetectionOptions.builder().detectionTime(5).build();
double detectionTime = machineDetectionOptions.getDetectionTime();
```

\
\
<a name="builder-class"></a>

## `Builder`

- [`Builder enabled(boolean enabled)`](#builder-enabled)
- [`Builder detectionTime(double detectionTime)`](#builder-detection-time)
- [`MachineDetectionOptions build()`](#builder-build)

------------------------------------------------------------------------------------------------------------------------

\
\
<a name="builder-enabled"></a>

## `enabled(enabled)`

### Description

Setter for the `enabled` field.

### Arguments

- `enabled`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if machine detection should
  be enabled for the call. Disabled by default.

### Returns

- [`MachineDetectionOptions.Builder`](./MachineDetectionOptions#builder-class) - Instance of the builder.

### Example

```java
MachineDetectionOptions.Builder machineDetectionOptionsBuilder = MachineDetectionOptions.builder().enabled(true);
```

\
\
<a name="builder-detection-time"></a>

## `detectionTime(detectionTime)`

### Description

Setter for the `detectionTime` field.

### Arguments

- `detectionTime`: [`double`](https://developer.android.com/reference/java/lang/Double) - Duration in seconds for which
  machine detection will run. Default value is `3.7` seconds. Shorter detection times (as little as 1 second) help
  identify voicemail pickup quickly, while longer detection times (up to 5 seconds) improve the accuracy of
  distinguishing between humans and machines.

### Returns

- [`MachineDetectionOptions.Builder`](./MachineDetectionOptions#builder-class) - Instance of the builder.

### Example

```java
MachineDetectionOptions.Builder machineDetectionOptionsBuilder = MachineDetectionOptions.builder().detectionTime(5);
```

\
\
<a name="builder-build"></a>

## `build()`

### Description

Builds a new instance of `MachineDetectionOptions`.

### Arguments

- `none`

### Returns

- [`MachineDetectionOptions`](./MachineDetectionOptions) - Instance of the `MachineDetectionOptions`.

### Example

```java
MachineDetectionOptions.Builder machineDetectionOptionsBuilder = MachineDetectionOptions.builder().enabled(true);
MachineDetectionOptions machineDetectionOptions = machineDetectionOptionsBuilder.build();
```
