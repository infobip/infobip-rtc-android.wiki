- [`void onIncomingWebrtcCall(IncomingWebrtcCallEvent incomingWebrtcCallEvent)`](#on-incoming-webrtc-call)

\
\
<a name="on-incoming-webrtc-call"></a>

## `onIncomingWebrtcCall(incomingWebrtcCallEvent)`

### Description

This callback method is triggered once an incoming WebRTC call event has been received.

### Arguments

- `incomingWebrtcCallEvent`: [`IncomingWebrtcCallEvent`](./IncomingWebrtcCallEvent) - Event object containing the
  received incoming WebRTC call, along with any associated custom data.

### Returns

- `N/A`

### Example

```java
IncomingCallEventListener incomingCallEventListener = incomingWebrtcCallEvent -> {
    IncomingWebrtcCall incomingWebrtcCall = incomingWebrtcCallEvent.getIncomingWebrtcCall();
    Map<String, String> customData = incomingWebrtcCallEvent.getCustomData();
};
```
