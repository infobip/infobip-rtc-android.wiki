- [`AudioDevice getActiveAudioDevice()`](#get-active-audio-device)

\
\
<a name="get-active-audio-device"></a>

## `getActiveAudioDevice()`

### Description

Getter for the `activeAudioDevice` field.

### Arguments

- `none`

### Returns

- [`AudioDevice`](./AudioDevice) - The value of the `activeAudioDevice` field representing the currently active audio
  device.

### Example

```java
AudioDeviceEventListener audioDeviceEventListener = new DefaultAudioDeviceEventListener() {
    @Override
    public void onActiveAudioDeviceChanged(@NonNull ActiveAudioDeviceChangedEvent activeAudioDeviceChangedEvent) {
        AudioDevice activeAudioDevice = activeAudioDeviceChangedEvent.getActiveAudioDevice();
    }
};
```
