# `extends` [`Call`](./Call)

- [`WhatsAppCallOptions options()`](#options)
- [`void setEventListener(WhatsAppCallEventListener whatsAppCallEventListener)`](#set-event-listener)
- [`WhatsAppCallEventListener getEventListener()`](#get-event-listener)

\
\
<a name="options"></a>

## `options()`

### Description

Returns call options used to construct a WhatsApp call.

### Arguments

- `none`

### Returns

- [`WhatsAppCallOptions`](./WhatsAppCallOptions) - Call options.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WhatsAppCall whatsAppCall = (WhatsAppCall) infobipRTC.getActiveCall();
WhatsAppCallOptions whatsAppCallOptions = whatsAppCall.options();
```

\
\
<a name="set-event-listener"></a>

## `setEventListener(whatsAppCallEventListener)`

### Description

Configures event handler for WhatsApp call events.

### Arguments

- `whatsAppCallEventListener`: [`WhatsAppCallEventListener`](./WhatsAppCallEventListener) - Interface with event methods
  that should be implemented, method per WhatsApp call event to be handled.

### Returns

- `N/A`

### Example

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WhatsAppCall whatsAppCall = (WhatsAppCall) infobipRTC.getActiveCall();
    whatsAppCall.setEventListener(new DefaultWhatsAppCallEventListener() {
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

Returns event handler for WhatsApp call events.

### Arguments

- `none`

### Returns

- [`WhatsAppCallEventListener`](./WhatsAppCallEventListener) - Interface that should be implemented in order to handle
  WhatsApp call events properly.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WhatsAppCall whatsAppCall = (WhatsAppCall) infobipRTC.getActiveCall();
WhatsAppCallEventListener whatsAppCallEventListener = whatsAppCall.getEventListener();
```
