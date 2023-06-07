- [`Set<AudioDevice> getAvailableAudioDevices()`](#get-available-audio-devices)

\
\
<a name="get-available-audio-devices"></a>

## `getAvailableAudioDevices()`

### Description

Getter for the `availableAudioDevices` field.

### Arguments

- `none`

### Returns

- [`Set<AudioDevice>`](./AudioDevice) - Value of the `availableAudioDevices` field representing a set of currently
  available audio device sorted by the priority order.

### Example

```java
AudioDeviceEventListener audioDeviceEventListener = new DefaultAudioDeviceEventListener() {
    @Override
    public void onAvailableAudioDevicesChanged(@NonNull AvailableAudioDevicesChangedEvent availableAudioDevicesChangedEvent) {
        Set<AudioDevice> availableAudioDevices = availableAudioDevicesChangedEvent.getAvailableAudioDevices();
    }
});
```