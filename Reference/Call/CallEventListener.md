- [`void onEstablished(CallEstablishedEvent callEstablishedEvent)`](#onEstablished)
- [`void onHangup(CallHangupEvent callHangupEvent)`](#onHangup)
- [`void onError(CallErrorEvent callErrorEvent)`](#onError)
- [`void onRinging(CallRingingEvent callRingingEvent)`](#onRinging)
- [`void onEarlyMedia(CallEarlyMediaEvent callEarlyMediaEvent)`](#onEarlyMedia)
- [`void onUpdated(CallUpdatedEvent callUpdatedEvent)`](#onUpdated)
\
\
<a name="onEstablished"></a>

## `onEstablished(callEstablishedEvent)`

### Description

Method that fires when call between two parties is established and media starts to flow.

### Arguments

- `callEstablishedEvent`: [*CallEstablishedEvent*](./CallEstablishedEvent) - Event instance with all relevant data.

### Returns

none
\
\
<a name="onHangup"></a>

## `onHangup(callHangupEvent)`

### Description

Method that fires when call that was established hangs up successfully.

### Arguments

- `callHangupEvent`: [*CallHangupEvent*](./CallHangupEvent) - Event instance with all relevant data.

### Returns

none
\
\
<a name="onError"></a>

## `onError(callErrorEvent)`

### Description

Method that fires when call fails with an error before it was established.

### Arguments

- `callErrorEvent`: [*CallErrorEvent*](./CallErrorEvent) - Event instance with all relevant data.

### Returns

none
\
\
<a name="onRinging"></a>

## `onRinging(callRingingEvent)`

### Description

Method that fires when outgoing call starts ringing at other party's device.

### Arguments

- `callRingingEvent`: [*CallRingingEvent*](./CallRingingEvent) - Event instance with all relevant data.

### Returns

none
\
\
<a name="onEarlyMedia"></a>

## `onEarlyMedia(callEarlyMediaEvent)`

### Description

Method that fires when there is a ringback tone from the other side. It is used for [*phone number*](./InfobipRTC#callPhoneNumber) calls only.

### Arguments

- `callEarlyMediaEvent`: [*CallEarlyMediaEvent*](./CallEarlyMediaEvent) - Event instance with all relevant data.

### Returns

none
\
\
<a name="onUpdated"></a>

## `onUpdated(callUpdatedEvent)`

### Description

Method that fires when call media is updated. Triggered when local or remote video is added to call or screen sharing started or stopped.

### Arguments

- `callUpdatedEvent`: [*CallUpdatedEvent*](./CallUpdatedEvent) - Received event with all relevant data.

### Returns

none
