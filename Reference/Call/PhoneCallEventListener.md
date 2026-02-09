# `extends` [`CallEventListener`](./CallEventListener)

- [`void onMachineDetectionFinished(MachineDetectionFinishedEvent machineDetectionFinishedEvent)`](#on-machine-detection-finished)
- [`void onMachineDetectionFailed(MachineDetectionFailedEvent machineDetectionFailedEvent)`](#on-machine-detection-failed)

\
\
<a name="on-machine-detection-finished"></a>

## `onMachineDetectionFinished(machineDetectionFinishedEvent)`

### Description

Method that is triggered
when [Automated Machine Detection (AMD)](https://www.infobip.com/docs/voice-and-video/calls#automated-machine-detection-understanding-calls-api)
has finished successfully. This event provides the detection result indicating whether a human or a machine answered the
call and a map of confidence scores for each detection class.

### Arguments

- `machineDetectionFinishedEvent`: [`MachineDetectionFinishedEvent`](./MachineDetectionFinishedEvent) - Event instance
  which contains the detection result and confidence ratings.

### Returns

- `N/A`

### Example

```java
@Override
public void onMachineDetectionFinished(MachineDetectionFinishedEvent machineDetectionFinishedEvent) {
    Log.d("InfobipRTC", "Machine detection finished with result: " + machineDetectionFinishedEvent.getDetectionResult());
}
```

\
\
<a name="on-machine-detection-failed"></a>

## `onMachineDetectionFailed(machineDetectionFailedEvent)`

### Description

Method that is triggered
when [Automated Machine Detection (AMD)](https://www.infobip.com/docs/voice-and-video/calls#automated-machine-detection-understanding-calls-api)
has failed containing the reason for the failure.

### Arguments

- `machineDetectionFailedEvent`: [`MachineDetectionFailedEvent`](./MachineDetectionFailedEvent) - Event instance which
  contains the reason for the failure.

### Returns

- `N/A`

### Example

```java
@Override
public void onMachineDetectionFailed(MachineDetectionFailedEvent machineDetectionFailedEvent) {
    Log.d("InfobipRTC", "Machine detection failed: " + machineDetectionFailedEvent.getReason());
}
```
