- [`void onIncomingCall(IncomingCallEvent incomingCallEvent)`](#on-incoming-call)
\
\
<a name="on-incoming-call"></a>

## `onIncomingCall(incomingCallEvent)`

### Description

Method executed once an incoming call event is received.

### Arguments

- `incomingCallEvent`: [`IncomingCallEvent`](./IncomingCallEvent) - Instance of the `IncomingCallEvent`.

### Returns

- `none`

### Example

```java
IncomingCallEventListener incomingCallEventListener = new IncomingCallEventListener() {
    @Override
    public void onIncomingCall(IncomingCallEvent incomingCallEvent) {
        IncomingCall incomingCall = incomingCallEvent.getIncomingCall();
        Log.d("WebRTC", "Received an incoming call from:  " + incomingCall.source());
    }
}
```
