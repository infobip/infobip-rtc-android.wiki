- [`String getReason()`](#get-reason)

\
\
<a name="get-reason"></a>

## `getReason()`

### Description

Getter for the `reason` field. This represents the reason why machine detection has failed.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Value of the `reason` field containing the
  reason for the failure.

### Example

```java
@Override
public void onMachineDetectionFailed(MachineDetectionFailedEvent machineDetectionFailedEvent) {
    Log.d("InfobipRTC", "Machine detection failed: " + machineDetectionFailedEvent.getReason());
}
```
