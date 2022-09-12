- [`void onEstablished(CallEstablishedEvent callEstablishedEvent)`](#on-established)
- [`void onHangup(CallHangupEvent callHangupEvent)`](#on-hangup)
- [`void onError(CallErrorEvent callErrorEvent)`](#on-error)
- [`void onRinging(CallRingingEvent callRingingEvent)`](#on-ringing)
- [`void onEarlyMedia(CallEarlyMediaEvent callEarlyMediaEvent)`](#on-early-media)
- [`void onUpdated(CallUpdatedEvent callUpdatedEvent)`](#on-updated)
\
\
<a name="on-established"></a>

## `onEstablished(callEstablishedEvent)`

### Description

Method that fires when call between two parties is established and media starts to flow.

### Arguments

- `callEstablishedEvent`: [`CallEstablishedEvent`](./CallEstablishedEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-hangup"></a>

## `onHangup(callHangupEvent)`

### Description

Method that fires when call that was established hangs up successfully.

### Arguments

- `callHangupEvent`: [`CallHangupEvent`](./CallHangupEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-error"></a>

## `onError(callErrorEvent)`

### Description

Method that fires when call fails with an error before it was established.

### Arguments

- `callErrorEvent`: [`CallErrorEvent`](./CallErrorEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-ringing"></a>

## `onRinging(callRingingEvent)`

### Description

Method that fires when outgoing call starts ringing at other party's device.

### Arguments

- `callRingingEvent`: [`CallRingingEvent`](./CallRingingEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-early-media"></a>

## `onEarlyMedia(callEarlyMediaEvent)`

### Description

Method that fires when there is a ringback tone from the other side. It is used for [`phone number`](./InfobipRTC#callPhoneNumber) calls only.

### Arguments

- `callEarlyMediaEvent`: [`CallEarlyMediaEvent`](./CallEarlyMediaEvent) - Event instance with all relevant data.

### Returns

- `none`
\
\
<a name="on-updated"></a>

## `onUpdated(callUpdatedEvent)`

### Description

Method that fires when call media is updated. Triggered when local or remote video is added to call or screen sharing started or stopped.

### Arguments

- `callUpdatedEvent`: [`CallUpdatedEvent`](./CallUpdatedEvent) - Received event with all relevant data.

### Returns

- `none`
