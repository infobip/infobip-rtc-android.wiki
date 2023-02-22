# `extends` [`Call`](./Call)

- [`PhoneCallOptions options()`](#options)
- [`void setEventListener(PhoneCallEventListener phoneCallEventListener)`](#set-event-listener)
- [`PhoneCallEventListener getEventListener()`](#get-event-listener)

\
\
<a name="options"></a>

## `options()`

### Description

Returns the call options with which the call was started.

\
\
<a name="set-event-listener"></a>

## `setEventListener(phoneCallEventListener)`

### Description

Configures event handler for phone call events.

### Arguments

- `phoneCallEventListener`: [`PhoneCallEventListener`](./PhoneCallEventListener) - Interface with event methods that should be implemented, method per phone call event to be handled.

### Returns

- `N/A`

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
PhoneCall phoneCall = infobipRTC.callPhone(callPhoneRequest);
phoneCall.setEventListener(new DefaultPhoneCallEventListener())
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

- [`PhoneCallEventListener`](./PhoneCallEventListener) - Interface that should be implemented in order to handle phone call events properly.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
PhoneCall phoneCall = infobipRTC.callPhone(callPhoneRequest);
PhoneCallEventListener phoneCallEventListener = phoneCall.getEventListener();
```

