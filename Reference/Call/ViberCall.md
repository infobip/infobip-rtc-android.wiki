# `extends` [`Call`](./Call)

- [`ViberCallOptions options()`](#options)
- [`void setEventListener(ViberCallEventListener viberCallEventListener)`](#set-event-listener)
- [`ViberCallEventListener getEventListener()`](#get-event-listener)

\
\
<a name="options"></a>

## `options()`

### Description

Returns call options used to construct a Viber call.

### Arguments

- `none`

### Returns

- [`ViberCallOptions`](./ViberCallOptions) - Call options.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ViberCall viberCall = (ViberCall) infobipRTC.getActiveCall();
ViberCallOptions viberCallOptions = viberCall.options();
```

\
\
<a name="set-event-listener"></a>

## `setEventListener(viberCallEventListener)`

### Description

Configures event handler for Viber call events.

### Arguments

- `viberCallEventListener`: [`ViberCallEventListener`](./ViberCallEventListener) - Interface with event methods that
  should be implemented, method per Viber call event to be handled.

### Returns

- `N/A`

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    ViberCall viberCall = (ViberCall) infobipRTC.getActiveCall();
    viberCall.setEventListener(new DefaultViberCallEventListener() {
        @Override
        public void onRinging(CallRingingEvent callRingingEvent) {
            Toast.makeText(getApplicationContext(), "Ringing!", Toast.LENGTH_LONG);
        }

        @Override
        public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
            Toast.makeText(getApplicationContext(), "Established!", Toast.LENGTH_LONG);
        }

        @Override
        public void onHangup(CallHangupEvent callHangupEvent) {
            Toast.makeText(getApplicationContext(), "Hangup!", Toast.LENGTH_LONG);
        }

        @Override
        public void onError(ErrorEvent errorEvent) {
            Toast.makeText(getApplicationContext(), "Error!", Toast.LENGTH_LONG);
        }
    });
}
```

\
\
<a name="get-event-listener"></a>

## `getEventListener()`

### Description

Returns event handler for Viber call events.

### Arguments

- `none`

### Returns

- [`ViberCallEventListener`](./ViberCallEventListener) - Interface that should be implemented in order to handle Viber
  call events properly.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ViberCall viberCall = (ViberCall) infobipRTC.getActiveCall();
ViberCallEventListener viberCallEventListener = viberCall.getEventListener();
```

