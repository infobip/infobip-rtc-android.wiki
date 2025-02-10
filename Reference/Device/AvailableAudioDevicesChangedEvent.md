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

- [`Set<AudioDevice>`](./AudioDevice) - The value of the `availableAudioDevices` field, which represents a set of
  currently available audio devices sorted by the priority order.

### Example

```java
AudioDeviceEventListener audioDeviceEventListener = new DefaultAudioDeviceEventListener() {
    @Override
    public void onAvailableAudioDevicesChanged(@NonNull AvailableAudioDevicesChangedEvent availableAudioDevicesChangedEvent) {
        Set<AudioDevice> availableAudioDevices = availableAudioDevicesChangedEvent.getAvailableAudioDevices();
    }
};
```
