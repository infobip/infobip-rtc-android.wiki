- [`void onIncomingApplicationCall(IncomingApplicationCallEvent incomingApplicationCallEvent)`](#on-incoming-application-call)

\
\
<a name="on-incoming-application-call"></a>

## `onIncomingApplicationCall(incomingCallEvent)`

### Description

Method executed once an incoming application call event is received.

### Arguments

- `incomingApplicationCallEvent`: [`IncomingApplicationCallEvent`](./IncomingApplicationCallEvent) - Instance of
  the `IncomingApplicationCallEvent`.

### Returns

- `N/A`

### Example

```java
IncomingApplicationCallEventListener incomingApplicationCallEventListener = new IncomingApplicationCallEventListener() {
    @Override
    public void onIncomingApplicationCall(IncomingApplicationCallEvent incomingApplicationCallEvent) {
        IncomingApplicationCall incomingApplicationCall = incomingApplicationCallEvent.getIncomingApplicationCall();
        Log.d("WebRTC", "Received an incoming application call from: " + incomingApplicationCall.from());
    }
}
```
