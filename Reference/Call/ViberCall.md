# `extends` [`Call`](./Call)

- [`ViberCallOptions options()`](#options)
- [`void setEventListener(ViberCallEventListener viberCallEventListener)`](#set-event-listener)
- [`ViberCallEventListener getEventListener()`](#get-event-listener)

\
\
<a name="options"></a>

## `options()`

### Description

Returns the call options with which the call was started.

\
\
<a name="set-event-listener"></a>

## `setEventListener(viberCallEventListener)`

### Description

Configures event handler for viber call events.

### Arguments

- `viberCallEventListener`: [`ViberCallEventListener`](./ViberCallEventListener) - Interface with event methods that should be implemented, method per viber call event to be handled.

### Returns

- `N/A`

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ViberCall viberCall = infobipRTC.callViber(callViberRequest);
viberCall.setEventListener(new DefaultViberCallEventListener())
```

\
\
<a name="get-event-listener"></a>

## `getEventListener()`

### Description

Returns event handler for viber call events.

### Arguments

- `none`

### Returns

- [`ViberCallEventListener`](./ViberCallEventListener) - Interface that should be implemented in order to handle viber call events properly.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
ViberCall viberCall = infobipRTC.callViber(callViberRequest);
ViberCallEventListener viberCallEventListener = viberCall.getEventListener();
```

