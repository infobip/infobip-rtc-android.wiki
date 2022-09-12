- [`void onIncomingCall(IncomingCallEvent incomingCallEvent)`](#on-incoming-call)
- [`void onIncomingApplicationCall(IncomingApplicationCallEvent incomingApplicationCallEvent)`](#on-incoming-application-call)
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

\
\
<a name="on-incoming-application-call"></a>

## `onIncomingApplicationCall(incomingCallEvent)`

### Description

Method executed once an incoming application call event is received.

### Arguments

- `incomingApplicationCallEvent`: [`IncomingApplicationCallEvent`](./IncomingApplicationCallEvent) - Instance of the `IncomingApplicationCallEvent`.

### Returns

- `none`

### Example

```java
IncomingCallEventListener incomingCallEventListener = new IncomingCallEventListener() {
    @Override
    public void onIncomingApplicationCall(IncomingApplicationCallEvent incomingApplicationCallEvent) {
        IncomingApplicationCall incomingApplicationCall = incomingApplicationCallEvent.getIncomingApplicationCall();
        Log.d("WebRTC", "Received an incoming application call from: " + incomingApplicationCall.from());
    }
}
```
