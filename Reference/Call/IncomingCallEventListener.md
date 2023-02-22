- [`void onIncomingWebrtcCall(IncomingWebrtcCallEvent incomingWebrtcCallEvent)`](#on-incoming-webrtc-call)

\
\
<a name="on-incoming-webrtc-call"></a>

## `onIncomingWebrtcCall(incomingWebrtcCallEvent)`

### Description

Method executed once an incoming WebRTC call event has been received

### Arguments

- `incomingWebrtcCallEvent`: [`IncomingWebrtcCallEvent`](./IncomingWebrtcCallEvent) - Event instance which contains incoming WebRTC call and the additional custom data received with the call.

### Returns

- `N/A`

### Example

```java
IncomingCallEventListener incomingCallEventListener = new IncomingCallEventListener() {
    @Override
    public void onIncomingWebrtcCall(IncomingWebrtcCallEvent incomingWebrtcCallEvent) {
        IncomingWebrtcCall incomingWebrtcCall = incomingWebrtcCallEvent.getIncomingWebrtcCall();
        Log.d("WebRTC", "Received an incoming webrtc call from:  " + incomingWebrtcCall.source().identifier());
        incomingWebrtcCall.accept();
    }
}
```
