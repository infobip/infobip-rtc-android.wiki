* [`String id()`](#id)
* [`CallOptions callOptions()`](#callOptions)
* [`CallStatus status()`](#status)
* [`void hangup()`](#hangup)
* [`void setEventListener(CallEventListener callEventListener)`](#setEventListener)
* [`void mute(boolean shouldMute)`](#mute)
* [`void sendDTMF(String dtmf) throws ActionFailedException`](#sendDTMF)
* [`void speakerphone(boolean enabled)`](#speakerphone)
* [`boolean muted()`](#muted)
* [`boolean speakerphone()`](#isSpeakerphone)

<a name="id"></a>
## `id()`

### Description
Returns ID of a call, unique identifier for every call on Infobip RTC platform.

### Arguments
none

### Returns
[`String`](https://developer.android.com/reference/java/lang/String) - Call ID.

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
Toast.makeText(getApplicationContext(), "Call ID: " + call.id(), Toast.LENGTH_LONG);
```

<a name="callOptions"></a>
## `callOptions()`

### Description
Returns call options used to construct a call.

### Arguments
none

### Returns
[`CallOptions`](./CallOptions) - Call options.

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);
CallOptions callOptions = CallOptions.builder().build();

OutgoingCall call = InfobipRTC.call(callRequest, callOptions);
Toast.makeText(getApplicationContext(), "Call options: " + call.callOptions(), Toast.LENGTH_LONG);
```

<a name="status"></a>
## `status()`

### Description
Returns current call status.

### Arguments
none

### Returns
[`CallStatus`](./CallStatus) - Call status.

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
Toast.makeText(getApplicationContext(), "Call status: " + call.status(), Toast.LENGTH_LONG);
```

<a name="hangup"></a>
## `hangup()`

### Description
Hangs up call, which ends up in both parties receiving hangup event, after hangup is processed by Infobip WebRTC platform.

### Arguments
none

### Returns
none

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new DefaultCallEventListener() {
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        call.hangup();
    }
});
```

<a name="setEventListener"></a>
## `setEventListener(callEventListener)`

### Description
Configures event handler for call events. There are 2 event types in Infobip RTC API, ones that are configured globally, per connection basis (RTC events), and ones that are configured per call basis (call events). This one handles call events.

### Arguments
* `callEventListener`: [*CallEventListener*](./CallEventListener) - Interface with event methods that should be implemented, method per call event to be handled.

### Returns
none

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new CallEventListener() {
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
});
```

<a name="mute"></a>
## `mute(shouldMute)`

### Description
Toggles mute option.

### Arguments
`shouldMute`: *boolean* - Whether call should be muted after action or not.

### Returns
none

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new DefaultCallEventListener() {
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        call.mute(true);
    }
});
```

<a name="sendDTMF"></a>
## `sendDTMF(dtmf) throws ActionFailedException`

### Description
Simulates key-press by sending DTMF (Dual-Tone Multi-Frequency) entry.

### Arguments
* `dtmf`: [*String*](https://developer.android.com/reference/java/lang/String) - One of the allowed DTMF characters (digits from `0` to `9`, `*` and `#`).

### Returns
none

### Throws
`ActionFailedException` - if sending fails for any reason.

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new DefaultCallEventListener() {
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        call.sendDTMF("1");
    }
});
```

<a name="speakerphone"></a>
## `speakerphone(enabled)`

### Description
Toggles whether sound should be played on speakerphone or not. When call is started, it is disabled by default.

### Arguments
`enabled`: *boolean* - Whether sound should be played on speakerphone or not.

### Returns
none

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
call.setEventListener(new DefaultCallEventListener() {
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        call.speakerphone(true);
    }
});
```
<a name="muted"></a>
## `muted()`

### Description
Returns information whether audio is muted or not.

### Arguments
none

### Returns
[`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Is audio muted

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
String muted = call.muted() ? "muted" : "not muted";
Toast.makeText(getApplicationContext(), "Audio is " + muted , Toast.LENGTH_LONG);
```

<a name="isSpeakerphone"></a>
## `speakerphone()`

### Description
Returns information whether speakerphone is enabled or not.

### Arguments
none

### Returns
[`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Is speakerphone on

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
String speakerphoneOn = call.speakerphone() ? "on" : "off";
Toast.makeText(getApplicationContext(), "Speakerphone is " + speakerphoneOn, Toast.LENGTH_LONG);
```