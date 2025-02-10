# `extends` [`Call`](./Call)

- [`PhoneCallOptions options()`](#options)
- [`void setEventListener(PhoneCallEventListener phoneCallEventListener)`](#set-event-listener)
- [`PhoneCallEventListener getEventListener()`](#get-event-listener)

\
\
<a name="options"></a>

## `options()`

### Description

Returns call options used to construct a phone call.

### Arguments

- `none`

### Returns

- [`PhoneCallOptions`](./PhoneCallOptions) - Call options.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
PhoneCall phoneCall = (PhoneCall) infobipRTC.getActiveCall();
PhoneCallOptions phoneCallOptions = phoneCall.options();
```

\
\
<a name="set-event-listener"></a>

## `setEventListener(phoneCallEventListener)`

### Description

Configures event handler for phone call events.

### Arguments

- `phoneCallEventListener`: [`PhoneCallEventListener`](./PhoneCallEventListener) - Interface with event methods that
  should be implemented, method per phone call event to be handled.

### Returns

- `N/A`

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    PhoneCall phoneCall = (PhoneCall) infobipRTC.getActiveCall();
    phoneCall.setEventListener(new DefaultPhoneCallEventListener() {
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

Returns event handler for phone call events.

### Arguments

- `none`

### Returns

- [`PhoneCallEventListener`](./PhoneCallEventListener) - Interface that should be implemented in order to handle phone
  call events properly.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
PhoneCall phoneCall = (PhoneCall) infobipRTC.getActiveCall();
PhoneCallEventListener phoneCallEventListener = phoneCall.getEventListener();
```

