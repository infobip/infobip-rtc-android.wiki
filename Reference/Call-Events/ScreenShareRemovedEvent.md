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
  screenshare removal.

### Example

```java
WebrtcCallEventListener webrtcCallEventListener = new DefaultWebrtcCallEventListener() {
    @Override
    public void onScreenShareRemoved(ScreenShareRemovedEvent screenShareRemovedEvent) {
        VideoRemovalReason reason = screenShareRemovedEvent.getReason();
    }
};
```
