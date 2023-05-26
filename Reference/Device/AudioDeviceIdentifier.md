- [`AudioDevice getAudioDevice()`](#get-audio-device)
- [`String getName()`](#get-name)
- [`int getPriorityLevel()`](#get-priority-level)

\
\
<a name="get-audio-device"></a>

## `getAudioDevice()`

### Description

Getter for the `audioDevice` field.

### Arguments

- `none`

### Returns

- [`AudioDevice`](./AudioDevice) - An enum value representing the audio device type.

### Example

```java
@Override
public void onActiveAudioDeviceChanged(@NonNull AudioDeviceIdentifier activeAudioDevice) {
    AudioDevice audioDevice = activeAudioDevice.getAudioDevice();
    Log.d("WebRTC", "Active audio device type is: " + audioDevice);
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

- [`String`](https://developer.android.com/reference/java/lang/String) - A human-readable name describing this audio
  device.

### Example

```java
@Override
public void onActiveAudioDeviceChanged(@NonNull AudioDeviceIdentifier activeAudioDevice) {
    String name = activeAudioDevice.getName();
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
public void onActiveAudioDeviceChanged(@NonNull AudioDeviceIdentifier activeAudioDevice) {
    int priorityLevel = activeAudioDevice.getPriorityLevel();
    Log.d("WebRTC", "Active audio device has prioriy level " + priorityLevel);
}
```