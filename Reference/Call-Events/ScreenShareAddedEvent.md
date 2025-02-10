- [`RTCVideoTrack getTrack()`](#get-track)

\
\
<a name="get-track"></a>

## `getTrack()`

### Description

Getter for the `track` field.

### Arguments

- `none`

### Returns

- [`RTCVideoTrack`](./RTCVideoTrack) - The value of the `track` field, which represents the local screenshare video
  track.

### Example

```java
WebrtcCallEventListener webrtcCallEventListener = new DefaultWebrtcCallEventListener() {
    @Override
    public void onScreenShareAdded(ScreenShareAddedEvent screenShareAddedEvent) {
        RTCVideoTrack localScreenShareTrack = screenShareAddedEvent.getTrack();
    }
};
```
