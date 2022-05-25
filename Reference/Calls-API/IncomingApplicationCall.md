# `extends` [`ApplicationCall`](./ApplicationCall)

- [`void setEventListener(ApplicationCallEventListener applicationCallEventListener)`](#set-event-listener)
- [`String from()`](#from)
- [`String fromDisplayName()`](#from-display-name)
- [`void accept()`](#accept)
- [`void accept(CallOptions callOptions)`](#accept-with-call-options)
- [`void decline()`](#decline)
\
\
<a name="set-event-listener"></a>

## `void setEventListener(ApplicationCallEventListener applicationCallEventListener)`

### Description

Configures event handler for application call events.

### Arguments

- `applicationCallEventListener`: [`ApplicationCallEventListener`](./ApplicationCallEventListener) - Interface that should be
  implemented in order to receive and handle application call events properly.

### Returns

- `none`

### Example

```java
conference.setEventListener(new ApplicationCallEventListener() {
        @Override
        public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
            Toast.makeText(getApplicationContext(), "Established!", Toast.LENGTH_LONG);
        }
    
        @Override
        public void onHangup(CallHangupEvent callHangupEvent) {
            Toast.makeText(getApplicationContext(), "Hangup!", Toast.LENGTH_LONG);
        }
    
        @Override
        public void onError(CallErrorEvent callErrorEvent) {
            Toast.makeText(getApplicationContext(), "Error!", Toast.LENGTH_LONG);
        }
    
        @Override
        public void onRinging(CallRingingEvent callRingingEvent) {
            Toast.makeText(getApplicationContext(), "Ringing!", Toast.LENGTH_LONG);
        }
    }
);
```

\
\
<a name="from"></a>

## `String from()`

### Description

Returns the identifier of the caller that made the call.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) -
Represents the identifier of the caller.

### Example

```java
IncomingCallEventListener incomingCallEventListener = new IncomingCallEventListener() {
    @Override
    public void onIncomingApplicationCall(IncomingApplicationCallEvent incomingApplicationCallEvent) {
        IncomingApplicationCall incomingApplicationCall = incomingApplicationCallEvent.getIncomingApplicationCall();
        Log.d("WebRTC", "Incoming application call from: " + incomingApplicationCall.from());
    }
};
```

\
\
<a name="from-display-name"></a>

## `String fromDisplayName()`

### Description

Returns the display identifier of the caller that made the call.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) -
Represents the display identifier of the caller.

### Example

```java
IncomingCallEventListener incomingCallEventListener = new IncomingCallEventListener() {
    @Override
    public void onIncomingApplicationCall(IncomingApplicationCallEvent incomingApplicationCallEvent) {
        IncomingApplicationCall incomingApplicationCall = incomingApplicationCallEvent.getIncomingApplicationCall();
        Log.d("WebRTC", "Incoming application call from display name: " + incomingApplicationCall.fromDisplayName());
    }
};
```

\
\
<a name="accept"></a>

## `void accept()`

### Description

Accepts incoming application call, which ends up in the call being connected to your application.

### Arguments

- `none`

### Returns

- `none`

### Example

```java
IncomingCallEventListener incomingCallEventListener = new IncomingCallEventListener() {
    @Override
    public void onIncomingApplicationCall(IncomingApplicationCallEvent incomingApplicationCallEvent) {
        IncomingCall incomingApplicationCall = incomingApplicationCallEvent.getIncomingCall();
        Log.d("WebRTC", "Received incoming application call from:  " + incomingApplicationCall.from());
        incomingApplicationCall.setEventListener(new DefaultApplicationCallEventListener());
        incomingApplicationCall.accept();
    }
};
```

\
\
<a name="accept-with-call-options"></a>

## `void accept(CallOptions callOptions)`

### Description

Accepts incoming application call, which ends up in the call being connected to your application.
This method overrides call options and lets you accept call with different ones.

### Arguments

- `callOptions`: [`CallOptions`](./CallOptions) - Call options.

### Returns

- `none`

### Example

```java
IncomingCallEventListener incomingCallEventListener = new IncomingCallEventListener() {
    @Override
    public void onIncomingApplicationCall(IncomingApplicationCallEvent incomingApplicationCallEvent) {
        IncomingApplicationCall incomingApplicationCall = incomingApplicationCallEvent.getIncomingCall();
        Log.d("WebRTC", "Received incoming application call from: " + incomingApplicationCall.from());
        incomingApplicationCall.setEventListener(new DefaultApplicationCallEventListener());

        VideoOptions videoOptions = VideoOptions.builder()
                                    .cameraOrientation(VideoOptions.CameraOrientation.FRONT)
                                    .build();
        
        CallOptions callOptions = CallOptions.builder()
                                  .video(true)
                                  .videoOptions(videoOptions)
                                  .build();

        incomingApplicationCall.accept(callOptions);
    }
};
```

\
\
<a name="decline"></a>

## `void decline()`

### Description

Declines incoming call.

### Arguments

- `none`

### Returns

- `none`

### Example

```java
IncomingCallEventListener incomingCallEventListener = new IncomingCallEventListener() {
    @Override
    public void onIncomingApplicationCall(IncomingApplicationCallEvent incomingApplicationCallEvent) {
        IncomingApplicationCall incomingApplicationCall = incomingApplicationCallEvent.getIncomingApplicationCall();
        Log.d("WebRTC", "Received incoming application call from: " + incomingApplicationCall.from());
        incomingApplicationCall.setEventListener(new DefaultApplicationCallEventListener());
        incomingApplicationCall.decline();
    }
};
```
