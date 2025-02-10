- [`BLUETOOTH`](#bluetooth)
- [`WIRED_HEADSET`](#wired-headset)
- [`EARPIECE`](#earpiece)
- [`SPEAKER`](#speaker)

---

- [`String getName()`](#get-name)
- [`int getPriorityLevel()`](#get-priority-level)

\
\
<a name="bluetooth"></a>

## `BLUETOOTH`

### Description

Audio device type representing bluetooth headset. Has the highest priority level 4.

\
\
<a name="wired-headset"></a>

## `WIRED_HEADSET`

### Description

Audio device type representing wired headset. Has the priority level 3.

\
\
<a name="earpiece"></a>

## `EARPIECE`

### Description

Audio device type representing earpiece. Has the priority level 2.

\
\
<a name="speaker"></a>

## `SPEAKER`

### Description

Audio device type representing speaker. Has the lowest priority level 1.

\
\
<a name="get-name"></a>

## `getName()`

### Description

Getter for the `name` field.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - The value of the `name` field representing a
  human-readable name describing the audio device type.

### Example

```java
String typeName = AudioDeviceType.BLUETOOTH.getName();
```

\
\
<a name="get-priority-level"></a>

## `getPriorityLevel()`

### Description

Getter for the `priorityLevel` field.

### Arguments

- `none`

### Returns

- [`int`](https://developer.android.com/reference/java/lang/Integer) - The value of the `priorityLevel` field
  representing
  the priority level of the audio device type. The value ranges from 1 to 4, where 1 represents the lowest priority
  and 4 represents the highest priority level.

### Example

```java
int priorityLevel = AudioDeviceType.BLUETOOTH.getPriorityLevel();
```
