- [`void onActiveAudioDeviceChanged(AudioDeviceIdentifier activeAudioDevice)`](#on-active-audio-device-changed)
- [`void onAvailableAudioDevicesChanged(Set<AudioDeviceIdentifier> availableAudioDevices)`](#on-available-audio-devices-changed)

\
\
<a name="on-active-audio-device-changed"></a>

## `onActiveAudioDeviceChanged(activeAudioDevice)`

### Description

Method that is triggered when the currently active audio device has changed.

### Arguments

- `activeAudioDevice`: [`AudioDeviceIdentifier`](./AudioDeviceIdentifier) - The identifier for the currently active
  audio device.

### Returns

- `N/A`

### Example

```java
AudioDeviceEventListener audioDeviceEventListener = new AudioDeviceEventListener() {
    // ...
    @Override
    public void onActiveAudioDeviceChanged(@NonNull AudioDeviceIdentifier activeAudioDevice) {
        String name = activeAudioDevice.getName();
        Log.d("WebRTC", String.format("Active audio device changed, now using %s", name));
    }
});
```

\
\
<a name="on-available-audio-devices-changed"></a>

## `onAvailableAudioDevicesChanged(availableAudioDevices)`

### Description

Method that is triggered when the currently available audio devices have changed i.e. when a new audio device is
connected or previously connected audio device is disconnected.

### Arguments

- `availableAudioDevices`: [`Set<AudioDeviceIdentifier>`](./AudioDeviceIdentifier) - The set of identifiers for
  currently available audio device sorted by the priority order.

### Returns

- `N/A`

### Example

```java
AudioDeviceEventListener audioDeviceEventListener = new AudioDeviceEventListener() {
    // ...
    @Override
    public void onAvailableAudioDevicesChanged(@NonNull Set<AudioDeviceIdentifier> availableAudioDevices) {
        Log.d("WebRTC", "Available audio devices list updated.");
        updateListOfAvailableDevices(availableAudioDevices);
    }
});
```