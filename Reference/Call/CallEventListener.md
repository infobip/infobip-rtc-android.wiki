- [`void onRinging(CallRingingEvent callRingingEvent)`](#on-ringing)
- [`void onEarlyMedia(CallEarlyMediaEvent callEarlyMediaEvent)`](#on-early-media)
- [`void onEstablished(CallEstablishedEvent callEstablishedEvent)`](#on-established)
- [`void onHangup(CallHangupEvent callHangupEvent)`](#on-hangup)
- [`void onError(ErrorEvent errorEvent)`](#on-error)
- [`void onCallRecordingStarted(CallRecordingStartedEvent callRecordingStartedEvent)`](#on-call-recording-started)
- [`void onReconnecting(ReconnectingEvent reconnectingEvent)`](#on-reconnecting)
- [`void onReconnected(ReconnectedEvent reconnectedEvent)`](#on-reconnected)
- [`void onTalkingWhileMuted(TalkingWhileMutedEvent talkingWhileMutedEvent)`](#on-talking-while-muted)

\
\
<a name="on-ringing"></a>

## `onRinging(callRingingEvent)`

### Description

This callback method is triggered when a call enters the ringing state.

### Arguments

- `callRingingEvent`: [`CallRingingEvent`](./CallRingingEvent) - Event object representing the ringing state. This event
  does not include any additional data.

### Returns

- `N/A`

\
\
<a name="on-early-media"></a>

## `onEarlyMedia(callEarlyMediaEvent)`

### Description

This callback method is triggered when early media playback becomes available prior to the call being established.

### Arguments

- `callEarlyMediaEvent`: [`CallEarlyMediaEvent`](./CallEarlyMediaEvent) - Event object representing early media
  playback. This event does not include any additional data.

### Returns

- `N/A`

\
\
<a name="on-established"></a>

## `onEstablished(callEstablishedEvent)`

### Description

This callback method is triggered when a call is successfully established.

### Arguments

- `callEstablishedEvent`: [`CallEstablishedEvent`](./CallEstablishedEvent) - Event object representing the established
  call state. This event does not include any additional data.

### Returns

- `N/A`

\
\
<a name="on-hangup"></a>

## `onHangup(callHangupEvent)`

### Description

This callback method is triggered when the call terminates, either successfully or due to an error.

### Arguments

- `callHangupEvent`: [`CallHangupEvent`](./CallHangupEvent) - Event object containing details about the call
  termination, including error codes.

### Returns

- `N/A`

\
\
<a name="on-error"></a>

## `onError(errorEvent)`

### Description

This callback method is triggered when a non-terminating error occurs during the call.

### Arguments

- `errorEvent`: [`ErrorEvent`](./ErrorEvent) - Event object containing details about the error, including error codes.

### Returns

- `N/A`

\
\
<a name="on-call-recording-started"></a>

## `onCallRecordingStarted(callRecordingStartedEvent)`

### Description

This callback method is triggered when the call recording starts.

### Arguments

- `callRecordingStartedEvent`: [`CallRecordingStartedEvent`](./CallRecordingStartedEvent) - Event object containing
  details about the recording type when call recording is started.

### Returns

- `N/A`

\
\
<a name="on-reconnecting"></a>

## `onReconnecting(reconnectingEvent)`

### Description

This callback method is triggered when the call initiates the reconnecting process.

### Arguments

- `reconnectingEvent`: [`ReconnectingEvent`](./ReconnectingEvent) - Event object representing the initiation of the
  call's reconnecting process. This event does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-reconnected"></a>

## `onReconnected(reconnectedEvent)`

### Description

This callback method is triggered when the call successfully reconnects.

### Arguments

- `reconnectedEvent`: [`ReconnectedEvent`](./ReconnectedEvent) - Event object representing the successful reconnection
  of the call. This event does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-talking-while-muted"></a>

## `onTalkingWhileMuted(talkingWhileMutedEvent)`

### Description

This callback method is triggered when the local participant is talking while muted and the `detectTalkingWhileMuted` option is enabled in [`AudioOptions`](./AudioOptions).

### Arguments

- `talkingWhileMutedEvent`: [`TalkingWhileMutedEvent`](./TalkingWhileMutedEvent) - Event object representing the detection of talking while muted.
  This event does not include any additional data.

### Returns

- `N/A`
