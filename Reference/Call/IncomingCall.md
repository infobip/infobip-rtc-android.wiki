- [`void accept()`](#accept)
- [`void decline()`](#decline)
- [`void decline(DeclineOptions declineOptions)`](#decline-with-decline-options)

\
\
<a name="accept"></a>

## `accept()`

### Description

Accepts an incoming call, which ends up in both parties receiving [`CallEstablishedEvent`](./CallEstablishedEvent), after accept is processed by Infobip WebRTC platform.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```java
IncomingCallEventListener incomingCallEventListener = new IncomingCallEventListener() {
    @Override
    public void onIncomingWebrtcCall(IncomingApplicationCallEvent incomingApplicationCallEvent) {
        IncomingWebrtcCall incomingWebrtcCall = incomingWebrtcCallEvent.getIncomingWebrtcCall();
        Log.d("WebRTC", "Received incoming WebRTC call from:  " + incomingWebrtcCall.source().identifier());
        incomingWebrtcCall.setEventListener(new DefaultWebrtcCallEventListener());
        incomingWebrtcCall.accept();
    }
};
```

\
\
<a name="decline"></a>

## `decline()`

### Description

Declines the incoming call, which ends up in both parties receiving the [`CallHangupEvent`](./CallHangupEvent), after decline is processed by Infobip WebRTC platform.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```java
IncomingCallEventListener incomingCallEventListener = new IncomingCallEventListener() {
    @Override
    public void onIncomingWebrtcCall(IncomingApplicationCallEvent incomingApplicationCallEvent) {
        IncomingWebrtcCall incomingWebrtcCall = incomingWebrtcCallEvent.getIncomingWebrtcCall();
        Log.d("WebRTC", "Received incoming WebRTC call from:  " + incomingWebrtcCall.source().identifier());
        incomingWebrtcCall.setEventListener(new DefaultWebrtcCallEventListener());
        incomingWebrtcCall.decline();
    }
};
```

\
\
<a name="decline-with-decline-options"></a>

## `decline(declineOptions)`

### Description

Declines the incoming call, which ends up in both parties receiving the [`CallHangupEvent`](./CallHangupEvent), after decline is processed by Infobip WebRTC platform.
[`DeclineOptions`](./DeclineOptions) give control over declining the call on all devices.

### Arguments

- `declineOptions`: [`DeclineOptions`](./DeclineOptions) - Additional option to decline an incoming call on all devices.

### Returns

- `N/A`

### Example

```java
IncomingCallEventListener incomingCallEventListener = new IncomingCallEventListener() {
    @Override
    public void onIncomingWebrtcCall(IncomingApplicationCallEvent incomingApplicationCallEvent) {
        IncomingWebrtcCall incomingWebrtcCall = incomingWebrtcCallEvent.getIncomingWebrtcCall();
        Log.d("WebRTC", "Received incoming WebRTC call from:  " + incomingWebrtcCall.source().identifier());
        incomingWebrtcCall.setEventListener(new DefaultWebrtcCallEventListener());
        incomingWebrtcCall.decline(DeclineOptions.builder().setDeclineOnAllDevices(true).build());
    }
};
```
