- [`VideoRemovalReason getReason()`](#get-reason)

\
\
<a name="get-reason"></a>

## `getReason()`

### Description

Getter for the `reason` field.

### Arguments

- `none`

### Returns

- [`VideoRemovalReason`](./VideoRemovalReason) - The value of the `reason` field, which represents the reason for
  camera video removal.

### Example

```java
ApplicationCallEventListener applicationCallEventListener = new DefaultApplicationCallEventListener() {
    @Override
    public void onCameraVideoRemoved(CameraVideoRemovedEvent cameraVideoRemovedEvent) {
        VideoRemovalReason reason = cameraVideoRemovedEvent.getReason();
    }
};
```