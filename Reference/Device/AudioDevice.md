- [`AudioDeviceType getAudioDeviceType()`](#get-audio-device-type)
- [`String getName()`](#get-name)
- [`int getPriorityLevel()`](#get-priority-level)

\
\
<a name="get-audio-device-type"></a>

## `getAudioDeviceType()`

### Description

Getter for the `audioDeviceType` field.

### Arguments

- `none`

### Returns

- [`AudioDeviceType`](./AudioDeviceType) - An enum value representing the audio device type.

### Example

```java
@Override
public void onActiveAudioDeviceChanged(@NonNull ActiveAudioDeviceChangedEvent activeAudioDeviceChangedEvent) {
    AudioDeviceType audioDeviceType = activeAudioDeviceChangedEvent.getActiveAudioDevice().getAudioDeviceType();
    Log.d("WebRTC", "Active audio device type is: " + audioDeviceType);
}
```

\
\
<a name="get-name"></a>

## `getName()`

### Description

Getter for the `name` field.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - A human-readable name describing the audio
  device. If device has no name (such as speaker and earpiece), default name for that audio device type is used.

### Example

```java
@Override
public void onActiveAudioDeviceChanged(@NonNull ActiveAudioDeviceChangedEvent activeAudioDeviceChangedEvent) {
    String name = activeAudioDeviceChangedEvent.getActiveAudioDevice().getName();
    Log.d("WebRTC", "Name of active audio device is " + name);
}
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

- [`int`](https://developer.android.com/reference/java/lang/Integer) - The priority level of the audio device. The value
  ranges from 1 to 4, where 1 represents the lowest priority and 4 represents the highest priority level.

### Example

```java
@Override
public void onActiveAudioDeviceChanged(@NonNull ActiveAudioDeviceChangedEvent activeAudioDeviceChangedEvent) {
    int priorityLevel = activeAudioDeviceChangedEvent.getActiveAudioDevice().getPriorityLevel();
    Log.d("WebRTC", "Active audio device has prioriy level " + priorityLevel);
}
```