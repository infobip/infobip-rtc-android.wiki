> **Note**
>
> Before you start with the migration, you need to upgrade the **infobip-rtc** dependency to version 2.1.0 or newer,
> which can be pulled from the Maven Central repository, and placed inside Your `build.gradle` file.

___

## [`PhoneCall callPhone(CallPhoneRequest callPhoneRequest, PhoneCallOptions phoneCallOptions)`](./InfobipRTC#call-phone-with-options)

If you previously used
the [`callPhoneNumber`](https://github.com/infobip/infobip-rtc-android-1.x-deprecated/wiki/InfobipRTC#call-phone-number)
method, start by migrating to the newly added [`callPhone`](./InfobipRTC#call-phone)
method. Just like before, this method is used to establish calls between WebRTC and phone endpoints.

### Arguments

The first argument changed from `CallRequest` to the more specific [`CallPhoneRequest`](./CallPhoneRequest).
Also, the second, optional, argument changed from `CallPhoneNumberOptions` to [`PhoneCallOptions`](./PhoneCallOptions).

> If you do not wish to use `PhoneCallOptions` argument in `callPhone` method, you can omit the second argument by using:
> > [`PhoneCall callPhone(CallPhoneRequest callPhoneRequest)`](./InfobipRTC#call-phone)

### Returns

The return type has changed to [`PhoneCall`](./PhoneCall), and should be used instead of the previously available 
[`OutgoingCall`](https://github.com/infobip/infobip-rtc-android-1.x-deprecated/wiki/OutgoingCall).
Consult the documentation of the [`PhoneCall`](./PhoneCall) to get familiar with the newly added methods that can be
used with it.

### Example

- Initiate a Phone call in SDK 1.x
```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(token, getApplicationContext(), "41793026727", new DefaultCallEventListener());
CallPhoneNumberOptions callPhoneNumberOptions = CallPhoneNumberOptions.builder().from("33712345678").build();

OutgoingCall call = InfobipRTC.callPhoneNumber(callRequest, callPhoneNumberOptions);
```

- Initiate a Phone call in SDK 2.0
```java
String token = obtainToken();
InfobipRTC infobipRTC = InfobipRTC.getInstance();

CallPhoneRequest callPhoneRequest = new CallPhoneRequest(token, getApplicationContext(), "41793026727", new DefaultPhoneCallEventListener());
PhoneCallOptions phoneCallOptions = PhoneCallOptions.builder().from("33712345678").build();

PhoneCall phoneCall = infobipRTC.callPhone(callPhoneRequest, phoneCallOptions);
```

## [`PhoneCall`](./PhoneCall)

Deprecated [`Call`](https://github.com/infobip/infobip-rtc-android-1.x-deprecated/wiki/Call) and newly added
[`PhoneCall`](./PhoneCall) support a similar set of methods, but there are some notable changes:

* [`options`](./PhoneCall#options) method now returns the [`PhoneCallOptions`](./PhoneCallOptions) instead of the
  previous `CallPhoneNumberOptions`
* If you previously configured
  [`RecordingOptions`](https://github.com/infobip/infobip-rtc-android-1.x-deprecated/wiki/RecordingOptions)
  on your individual calls, please note that this not supported yet, when migrating to RTC SDK 2.0 (for more details,
  consult [Recording](#recording) section of the migration guide),
* [`source`](./Call#source) and [`destination`](./Call#destination) methods now return the [`Endpoint`](./Endpoint)
  object.
* [`setEventListener`](./PhoneCall#set-event-listener) method's argument type has been changed to
  [`PhoneCallEventListener`](./PhoneCallEventListener), as opposed to the previous `CallEventListener`.
  Also, the [`getEventListener`](./PhoneCall#get-event-listener) method now
  returns [`PhoneCallEventListener`](./PhoneCallEventListener), instead of the previous `CallEventListener`.
* A new [`counterpart`](./Call#counterpart) method has been introduced to make accessing the remote endpoint easier in
  your own application. It returns an [`Endpoint`](./Endpoint) object.

## [`PhoneCallEventListener`](./PhoneCallEventListener)

There are several breaking changes concerning the configuration of the event handlers that respond to the received
events.
Breaking changes in context to events are caused either by an event or its payload being changed, or a new event being
introduced.

### [`CallRingingEvent`](./CallRingingEvent)

There are no changes to the payload of the `CallRingingEvent`

### [`CallEarlyMediaEvent`](./CallEarlyMediaEvent)

There are no changes to the payload of the `CallEarlyMediaEvent`

### [`CallEstablishedEvent`](./CallEstablishedEvent)

The payload of the `CallEstablishedEvent` has changed.
Event though the local and remote video media that was previously passed through `CallEstablishedEvent` was never used 
in the context of phone calls, it is important to note that this event's payload is now empty.

### [`CallHangupEvent`](./CallHangupEvent)

There are no changes to the payload of the `CallHangupEvent`

### [`ErrorEvent`](./ErrorEvent)

`ErrorEvent` was introduced instead of the previous `CallErrorEvent`, and you should now use `getErrorCode` method
instead of the previous `getReason` method. Note that the return type of these methods stayed the same, they both
provide you with an appropriate [`ErrorCode`](./ErrorCode)

When using SDK 2.0, you may encounter
[`Calls API error codes`](https://www.infobip.com/docs/essentials/response-status-and-error-codes#calls-api-error-codes)
and [`WebRTC error codes`](https://www.infobip.com/docs/essentials/response-status-and-error-codes#webrtc-error-codes).

Note that [`ErrorEvent`](./ErrorEvent) event is now emitted only when a call encounters an error which **does not**
hang up the call, unlike the case with receiving error events before.

\
\
<a name="recording"></a>

## Recording

If you already have [Recording add-on](https://www.infobip.com/docs/voice-and-video/add-ons#recording) enabled on account
level, you can set the recording preferences under `Channels & Numbers > WebRTC > Recording` or control it via `ALWAYS`,
`ON_DEMAND` and `DISABLED` recording flag when [generating the token](https://www.infobip.com/docs/api#programmable-communications/webrtc/generate-webrtc-token)
for the session.

When `ON_DEMAND` flag is used, [`RecordingOptions`](./RecordingOptions) should be passed via
[`PhoneCallOptions`](./PhoneCallOptions). Note that [`RecordingOptions`](./RecordingOptions) are different from the previously
available [`RecordingOptions`](https://github.com/infobip/infobip-rtc-android-1.x-deprecated/wiki/RecordingOptions) (1.x).

To determine the expected behaviour when combining any of these three elements, consult the
[`Outcome of the recording`](https://www.infobip.com/docs/voice-and-video/webrtc#recordwebrtc-calls-features) table.

To access recording files, use the available [`API`](https://www.infobip.com/docs/api/channels/voice/calls/files-and-recordings/get-dialogs-recordings)
or [`Portal`](https://portal.infobip.com/apps/voice/recording/dialogs), passing [`call identifier`](./Call#id) as the `callId` parameter.


