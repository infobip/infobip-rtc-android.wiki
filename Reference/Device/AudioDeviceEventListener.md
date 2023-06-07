- [`void onActiveAudioDeviceChanged(ActiveAudioDeviceChangedEvent activeAudioDeviceChangedEvent)`](#on-active-audio-device-changed)
- [`void onAvailableAudioDevicesChanged(AvailableAudioDevicesChangedEvent availableAudioDevicesChangedEvent)`](#on-available-audio-devices-changed)

\
\
<a name="on-active-audio-device-changed"></a>

## `onActiveAudioDeviceChanged(activeAudioDeviceChangedEvent)`

### Description

Method that is triggered when the currently active audio device has changed.

### Arguments

- `activeAudioDeviceChangedEvent`: [`ActiveAudioDeviceChangedEvent`](./ActiveAudioDeviceChangedEvent) - An event
  instance containing a newly active audio device.

### Returns

- `N/A`

### Example

```java
AudioDeviceEventListener audioDeviceEventListener = new DefaultAudioDeviceEventListener() {
    @Override
    public void onActiveAudioDeviceChanged(@NonNull ActiveAudioDeviceChangedEvent activeAudioDeviceChangedEvent) {
        String name = activeAudioDeviceChangedEvent.getActiveAudioDevice().getName();
        Log.d("WebRTC", String.format("Active audio device changed, now using %s", name));
    }
});
```

\
\
<a name="on-available-audio-devices-changed"></a>

## `onAvailableAudioDevicesChanged(availableAudioDevicesChangedEvent)`

### Description

Method that is triggered when the currently available audio devices have changed i.e. when a new audio device is
connected or previously connected audio device is disconnected.

### Arguments

- `availableAudioDevicesChangedEvent`: [`AvailableAudioDevicesChangedEvent`](./AvailableAudioDevicesChangedEvent) - An
  event instance containing a set of newly available audio devices.

### Returns

- `N/A`

### Example

```java
AudioDeviceEventListener audioDeviceEventListener = new DefaultAudioDeviceEventListener() {
    @Override
    public void onAvailableAudioDevicesChanged(@NonNull AvailableAudioDevicesChangedEvent availableAudioDevicesChangedEvent) {
        Log.d("WebRTC", "Available audio devices have changed.");
        updateListOfAvailableAudioDevices(availableAudioDevicesChangedEvent.getAvailableAudioDevices());
    }
});
```