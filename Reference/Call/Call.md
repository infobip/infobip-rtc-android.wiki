- [`String id()`](#id)
- [`CallStatus status()`](#status)
- [`int duration()`](#duration)
- [`Date startTime()`](#start-time)
- [`Date establishTime()`](#establish-time)
- [`Date endTime()`](#end-time)
- [`Endpoint source()`](#source)
- [`Endpoint destination()`](#destination)
- [`Endpoint counterpart()`](#counterpart)
- [`void mute(boolean shouldMute) throws ActionFailedException`](#mute)
- [`boolean muted()`](#muted)
- [`void speakerphone(boolean enabled)`](#set-speakerphone)
- [`boolean speakerphone()`](#get-speakerphone)
- [`void sendDTMF(String dtmf) throws ActionFailedException`](#send-dtmf)
- [`void setNetworkQualityEventListener(NetworkQualityEventListener networkQualityEventListener)`](#set-network-quality-event-listener)
- [`NetworkQualityEventListener getNetworkQualityEventListener()`](#get-network-quality-event-istener)
- [`void hangup()`](#hangup)
- [`AudioDeviceManager audioDeviceManager()`](#audio-device-manager)

\
\
<a name="id"></a>

## `id()`

### Description

Returns a unique call identifier.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Call ID.

### Example

```java
String token = obtainToken();
InfobipRTC infobipRTC = InfobipRTC.getInstance();

CallWebrtcRequest callWebrtcRequest = new CallWebrtcRequest(
    token,
    getApplicationContext(),
    "45g2gql9ay4a2blu55uk1628",
    new DefaultWebrtcCallEventListener()
);

WebrtcCall webrtcCall = infobipRTC.callWebrtc(callWebrtcRequest);
Toast.makeText(getApplicationContext(), "Call ID: " + webrtcCall.id(), Toast.LENGTH_LONG);
```

\
\
<a name="status"></a>

## `status()`

### Description

Returns current call status.

### Arguments

- `none`

### Returns

- [`CallStatus`](./CallStatus) - Call status.

### Example

```java
String token = obtainToken();
InfobipRTC infobipRTC = InfobipRTC.getInstance();

CallWebrtcRequest callWebrtcRequest = new CallWebrtcRequest(
    token,
    getApplicationContext(),
    "45g2gql9ay4a2blu55uk1628",
    new DefaultWebrtcCallEventListener()
);

WebrtcCall webrtcCall = infobipRTC.callWebrtc(callWebrtcRequest);
Toast.makeText(getApplicationContext(), "Call status: " + webrtcCall.status(), Toast.LENGTH_LONG);
```

\
\
<a name="duration"></a>

## `duration()`

### Description

Returns call duration in seconds calculated from the time call was established. `0` if the call has not been established yet.

### Arguments

- `none`

### Returns

- [`int`](https://developer.android.com/reference/java/lang/Integer) - Call duration in seconds

### Example

```java
String token = obtainToken();
InfobipRTC infobipRTC = InfobipRTC.getInstance();

CallWebrtcRequest callWebrtcRequest = new CallWebrtcRequest(
    token,
    getApplicationContext(),
    "45g2gql9ay4a2blu55uk1628",
    new DefaultWebrtcCallEventListener()
);

WebrtcCall webrtcCall = infobipRTC.callWebrtc(callWebrtcRequest);
webrtcCall.setEventListener(new WebrtcCallEventListener() {
    // ...
    @Override
    public void onHangup(CallHangupEvent callHangupEvent) {
        int durationInSeconds = webrtcCall.duration();
        int seconds = durationInSeconds % 60;
        long minutes = durationInSeconds / 60 % 60;
        long hours = durationInSeconds / 3600;
        String duration = String.format(Locale.getDefault(), "%02d:%02d:%02d", hours, minutes, seconds);
        Toast.makeText(getApplicationContext(), "Duration: " + duration, Toast.LENGTH_LONG);
    }
});
```

\
\
<a name="start-time"></a>

## `startTime()`

### Description

Returns the time when the call started (but was not yet established). Initially, startTime is `null`.

### Arguments

- `none`

### Returns

- [`Date`](https://developer.android.com/reference/java/util/Date) - Time when the call was initiated

### Example

```java
String token = obtainToken();
InfobipRTC infobipRTC = InfobipRTC.getInstance();

CallWebrtcRequest callWebrtcRequest = new CallWebrtcRequest(
    token,
    getApplicationContext(),
    "45g2gql9ay4a2blu55uk1628",
    new DefaultWebrtcCallEventListener()
);

WebrtcCall webrtcCall = infobipRTC.callWebrtc(callWebrtcRequest);
Toast.makeText(getApplicationContext(), "Start time: " + webrtcCall.startTime(), Toast.LENGTH_LONG).show();
```

\
\
<a name="establish-time"></a>

## `establishTime()`

### Description

Returns the time when the call was established. Initially, establishTime is `null`.

### Arguments

- `none`

### Returns

- [`Date`](https://developer.android.com/reference/java/util/Date) - Time when the call was established

### Example

```java
String token = obtainToken();
InfobipRTC infobipRTC = InfobipRTC.getInstance();

CallWebrtcRequest callWebrtcRequest = new CallWebrtcRequest(
    token,
    getApplicationContext(),
    "45g2gql9ay4a2blu55uk1628",
    new DefaultWebrtcCallEventListener()
);

WebrtcCall webrtcCall = infobipRTC.callWebrtc(callWebrtcRequest);
webrtcCall.setEventListener(new WebrtcCallEventListener() {
    // ...
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        Toast.makeText(getApplicationContext(), "Establish time: " + webrtcCall.establishTime(), Toast.LENGTH_LONG);
    }
});
```

\
\
<a name="end-time"></a>

## `endTime()`

### Description

Returns the time when the call finished. Initially, endTime is `null`.

### Arguments

- `none`

### Returns

- [`Date`](https://developer.android.com/reference/java/util/Date) - Time when the call finished

### Example

```java
String token = obtainToken();
InfobipRTC infobipRTC = InfobipRTC.getInstance();

CallWebrtcRequest callWebrtcRequest = new CallWebrtcRequest(
    token,
    getApplicationContext(),
    "45g2gql9ay4a2blu55uk1628",
    new DefaultWebrtcCallEventListener()
);

WebrtcCall webrtcCall = infobipRTC.callWebrtc(callWebrtcRequest);
webrtcCall.setEventListener(new WebrtcCallEventListener() {
    // ...
    @Override
    public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
        webrtcCall.hangup();
    }

    @Override
    public void onHangup(CallHangupEvent callHangupEvent) {
        Toast.makeText(getApplicationContext(), "End time: " + webrtcCall.endTime(), Toast.LENGTH_LONG);
    }
});
```

\
\
<a name="source"></a>

## `source()`

### Description

Returns the endpoint from which the call originated.

### Arguments

- `none`

### Returns

- [`Endpoint`](./Endpoint) - Endpoint which initiated the call

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
Endpoint source = infobipRTC.getActiveCall().source();
```

\
\
<a name="destination"></a>

## `destination()`

### Description

Returns the endpoint which received the call.

### Arguments

- `none`

### Returns

- [`Endpoint`](./Endpoint) - Endpoint which received the call

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
Endpoint destination = infobipRTC.getActiveCall.destination();
```

\
\
<a name="counterpart"></a>

## `counterpart()`

### Description

Returns the remote endpoint which is participating in the call.

### Arguments

- `none`

### Returns

- [`Endpoint`](./Endpoint) - Remote endpoint which is participating in the call.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
Endpoint counterpart = infobipRTC.getActiveCall.counterpart();
```

\
\
<a name="mute"></a>

## `mute(houldMute) throws ActionFailedException`

### Description

Controls whether the user's audio in the call should be muted after this action. Disabled by default.

### Arguments

- `shouldMute`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the audio should be muted, otherwise `false`.

### Returns

- `N/A`

### Throws

- [`ActionFailedException`](./ActionFailedException) - if muting fails for any reason.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
webrtcCall.mute();
```

\
\
<a name="muted"></a>

## `muted()`

### Description

Returns the information whether the user's audio is muted or not.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the audio is muted, otherwise `false`.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
webrtcCall.mute(!webrtcCall.muted());
```

\
\
<a name="set-speakerphone"></a>

## `speakerphone(enabled)`

### Description

Controls whether the audio should be played on the speakerphone. Disabled by default. If disabled, the audio will be
played through the next available audio device based on the priority order.

### Arguments

- `enabled`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the audio should be
  played on the speakerphone, otherwise `false`.

### Returns

- `N/A`

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
webrtcCall.speakerphone(true);
```

\
\
<a name="get-speakerphone"></a>

## `speakerphone()`

### Description

Returns information whether speakerphone is enabled.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the speakerphone is enabled, otherwise `false`.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
webrtcCall.speakerphone(!webrtcCall.speakerphone());
```

\
\
<a name="send-dtmf"></a>

## `sendDTMF(dtmf) throws ActionFailedException`

### Description

Simulates key-press by sending DTMF (Dual-Tone Multi-Frequency) entry.

### Arguments

- `dtmf`: [`String`](https://developer.android.com/reference/java/lang/String) - One of the allowed DTMF characters:
    - digits: `0` to `9`
    - letters: `A` to `D`
    - symbols: `*` and `#`

### Returns

- `N/A`

### Throws

- [`ActionFailedException`](./ActionFailedException) - if sending DTMF fails for any reason.

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
webrtcCall.sendDTMF("7");
```

\
\
<a name="set-network-quality-event-listener"></a>
## `setNetworkQualityEventListener(networkQualityEventListener)`

### Description

Configures event handler for network quality events.

### Arguments

- `networkQualityEventListener`: [`NetworkQualityEventListener`](./NetworkQualityEventListener) - Interface that should be implemented in order to handle network quality events properly.

### Returns

- `N/A`

### Example

```java
String token = obtainToken();
InfobipRTC infobipRTC = InfobipRTC.getInstance();

CallWebrtcRequest callWebrtcRequest = new CallWebrtcRequest(
    token,
    getApplicationContext(),
    "45g2gql9ay4a2blu55uk1628",
    new DefaultWebrtcCallEventListener()
);

WebrtcCall webrtcCall = infobipRTC.callWebrtc(callWebrtcRequest);

webrtcCall.setNetworkQualityEventListener(new NetworkQualityEventListener() {
    @Override
    public void onNetworkQualityChanged(NetworkQualityChangedEvent networkQualityChangedEvent) {
        runOnUiThread(() -> {
            NetworkQuality networkQuality = networkQualityChangedEvent.getNetworkQuality();
            Log.d("WebRTC", String.format("Local network quality is: %s (score: %s)", networkQuality, networkQuality.getScore()));
        });
    }
});
```

\
\
<a name="get-network-quality-event-listener"></a>

## `getNetworkQualityEventListener()`

### Description

Returns event handler for network quality events.

### Arguments

- `none`

### Returns

- [`NetworkQualityEventListener`](./NetworkQualityEventListener) -
  Interface that should be implemented in order to handle network quality events properly.

### Example

```java
String token = obtainToken();
InfobipRTC infobipRTC = InfobipRTC.getInstance();

CallWebrtcRequest callWebrtcRequest = new CallWebrtcRequest(
    token,
    getApplicationContext(),
    "45g2gql9ay4a2blu55uk1628",
    new DefaultWebrtcCallEventListener()
);

WebrtcCall webrtcCall = infobipRTC.callWebrtc(callWebrtcRequest);

NetworkQualityEventListner networkQualityEventListner = webrtcCall.getNetworkQualityEventListener();
```

\
\
<a name="hangup"></a>

## `hangup()`

### Description

Hangs up the call, which ends up in both parties receiving the [`CallHangupEvent`](./CallHangupEvent), after
the hangup is processed by Infobip WebRTC platform.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
webrtcCall.hangup();
```

\
\
<a name="audio-device-manager"></a>

## `audioDeviceManager()`

### Description

Returns the instance of [`AudioDeviceManager`](./AudioDeviceManager) that should be used to manage the audio devices in
the current call.

### Arguments

- `none`

### Returns

- [`AudioDeviceManager`](./AudioDeviceManager) - An instance of `AudioDeviceManager` specifically designed for handling
  audio devices.

### Example

```java 
InfobipRTC infobipRTC = InfobipRTC.getInstance();
WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
Set<AudioDeviceIdentifier> availableDevices = webrtcCall.audioDeviceManager().getAvailableAudioDevices();
```