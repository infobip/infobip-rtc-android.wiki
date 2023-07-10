> **Note**
>
> Before you start with the migration, you need to upgrade the **infobip-rtc** dependency to version 2.1.0 or newer,
> which can be pulled from the Maven Central repository, and placed inside Your `build.gradle` file.

___

## [`WebrtcCall callWebrtc(CallWebrtcRequest callWebrtcRequest, WebrtcCallOptions webrtcCallOptions)`](./InfobipRTC#call-webrtc-with-options)

If you previously used the [`call`](https://github.com/infobip/infobip-rtc-android-1.x-deprecated/wiki/InfobipRTC#call)
method, start by migrating to the newly added [`callWebrtc`](./InfobipRTC#call-webrtc) method. 
Same as before, this method is used to establish calls between two WebRTC endpoints.

### Arguments

The first argument changed from `CallRequest` to the more specific `CallWebrtcRequest`.
Also, the second, optional, argument changed
from [`CallOptions`](https://github.com/infobip/infobip-rtc-android-1.x-deprecated/wiki/CallOptions)
to [`WebrtcCallOptions`](./WebrtcCallOptions).

> If you do not wish to use `WebrtcCallOptions` argument in `callWebrtc` method, you can omit the second argument by
> using: [`WebrtcCall callWebrtc(CallWebrtcRequest callWebrtcRequest)`](./InfobipRTC#call-webrtc)

### Returns

The return type has changed to [`WebrtcCall`](./WebrtcCall) and should be used instead of the previously available
[`OutgoingCall`](https://github.com/infobip/infobip-rtc-android-1.x-deprecated/wiki/OutgoingCall).
Consult the documentation of the [`WebrtcCall`](./WebrtcCall) to get familiar with the newly added methods that can be
used with it.

### Example

- Initiate a WebRTC call with video in SDK 1.x
```java
String token = obtainToken();
CallRequest callRequest = new CallRequest(token, getApplicationContext(), "Alice", new DefaultCallEventListener());
CallOptions callOptions = CallOptions.builder().video(true).build();

OutgoingCall call = InfobipRTC.call(callRequest, callOptions);
```

- Initiate a WebRTC call with video in SDK 2.0
```java
String token = obtainToken();
InfobipRTC infobipRTC = InfobipRTC.getInstance();

CallWebrtcRequest callWebrtcRequest = new CallWebrtcRequest(token, getApplicationContext(), "Alice", new DefaultWebrtcCallEventListener());
WebrtcCallOptions webrtcCallOptions = WebrtcCallOptions.builder().video(true).build();

WebrtcCall call = infobipRTC.callWebrtc(callWebrtcRequest, webrtcCallOptions);
```

___
## [`WebrtcCall`](./WebrtcCall)

Deprecated [`Call`](https://github.com/infobip/infobip-rtc-android-1.x-deprecated/wiki/Call) and newly added
[`WebrtcCall`](./WebrtcCall) support a similar set of methods, but there are some notable changes:

* [`options`](./WebrtcCall#options) method now returns the [`WebrtcCallOptions`](./WebrtcCallOptions) instead of the
  previous [`CallOptions`](https://github.com/infobip/infobip-rtc-android-1.x-deprecated/wiki/CallOptions)
* If you previously configured
  [`RecordingOptions`](https://github.com/infobip/infobip-rtc-android-1.x-deprecated/wiki/RecordingOptions) on your
  individual calls, please note that this is not supported yet when migrating to RTC SDK 2.0 (for more details,
  consult [Recording](#recording) section of the migration guide),
* [`source`](./Call#source) and [`destination`](./Call#destination) methods now return the [`Endpoint`](./Endpoint)
  object.
* `localVideo` method was renamed to [`cameraVideo`](./WebrtcCall#camera-video), which lets you turn Your camera on or
  off.
* `hasLocalVideo` and `hasRemoteVideo` methods have been renamed to [`hasCameraVideo`](./WebrtcCall#has-camera-video)
  and [`hasRemoteCameraVideo`](./WebrtcCall#has-remote-camera-video).
  Also, [`hasRemoteScreenShare`](./WebrtcCall#has-remote-screen-share) method has been added to differentiate between
  remote camera video and remote screen share, as the old `hasRemoteVideo` method returned true for any remote video
  track, whether it was camera or screen share.
* `localVideoTrack` method was split in two methods: [`localCameraTrack`](./WebrtcCall#local-camera-track)
  and [`localScreenShareTrack`](./WebrtcCall#local-screen-share-track), which return local camera video track, and local
  screen share track, respectfully.
* `remoteVideoTrack` method was split in two methods: [`remoteCameraTrack`](./WebrtcCall#remote-camera-track)
  and [`remoteScreenShareTrack`](./WebrtcCall#remote-screen-share-track), which return remote camera video track, and
  remote screen share track, respectfully.
* [`setEventListener`](./WebrtcCall#set-event-listener) method's argument type has been changed
  to [`WebrtcCallEventListener`](./WebrtcCallEventListener), as opposed to the previous `CallEventListener`. Also,
  the [`getEventListener`](./WebrtcCall#get-event-listener) method now
  returns [`WebrtcCallEventListener`](./WebrtcCallEventListener), instead of the previous `CallEventListener`.
* A new [`customData`](./WebrtcCall#custom-data) method has been introduced. It gives you access to custom data you send
  when making a WebRTC call. This method returns a map with string key-value pairs.
* A new [`counterpart`](./Call#counterpart) method has been introduced to make accessing the remote endpoint easier in
  your own application. It returns an [`Endpoint`](./Endpoint) object.
* `recordingOptions` method has been removed from the new [`WebrtcCall`](./WebrtcCall)
___
## [`WebrtcCallEventListener`](./WebrtcCallEventListener)

There are several breaking changes concerning the configuration of the event handlers that respond to the received
events.
Breaking changes in context to events are caused either by an event or its payload being changed, or a new even being
introduced.

### [`CallRingingEvent`](./CallRingingEvent)

There are no changes to the payload of the `CallRingingEvent`

### [`CallEarlyMediaEvent`](./CallEarlyMediaEvent)

There are no changes to the payload of the `CallEarlyMediaEvent`

### [`CallEstablishedEvent`](./CallEstablishedEvent)

The payload of the `CallEstablishedEvent` has changed.
While local and remote video media was passed before, this event's payload is now empty, as the aforementioned payload
is now passed through video-related events that we will mention later in this guide.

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

### Local and remote video events

In the versions before SDK 2.0, when either side in a call turned their camera video or screen share on or off,
a `CallUpdatedEvent` event was emitted.

With the SDK 2.0 release, a set of new events should be handled for camera and screen share scenarios:

* For local video and screen share handling, you will receive the following events which you need to handle:
  * [`CameraVideoAddedEvent`](./CameraVideoAddedEvent)
  * [`CameraVideoUpdatedEvent`](./CameraVideoUpdatedEvent)
  * [`ScreenShareAddedEvent`](./ScreenShareAddedEvent)
  * [`ScreenShareRemovedEvent`](./ScreenShareRemovedEvent)

> When you remove local camera or screen share video, their respective handler will trigger:
 >  * `onCameraVideoRemoved` for removing local camera video.
 >  * `onScreenShareRemoved` for removing local screen share.
 
* For remote video and screen share handling, you will receive the following events which you need to handle:
  * [`CameraVideoAddedEvent`](./CameraVideoAddedEvent)
  * [`ScreenShareAddedEvent`](./ScreenShareAddedEvent)

> When you remove local camera or screen share video, their respective handler will trigger:
  >  * `onRemoteCameraVideoRemoved` for removing remote camera video.
  >  * `onRemoteScreenShareRemoved` for removing remote screen share.

Consult the above listed links for documentation to get familiar with events and their payloads.

> **Note**
> All the events should be registered with their respective handlers in Your implementation of `WebrtcCallEventListener`

### Remote audio event handling

Among new event handling methods, there are also two new methods to handle remote audio changes:
* `onRemoteMuted` method is triggered when a remote endpoint becomes muted in a WebRTC call.
* `onRemoteUnmuted` method is triggered when a remote endpoint becomes unmuted in a WebRTC call.

## Receiving a WebRTC call

When migrating to SDK 2.0, in order to receive a WebRTC call, you will need to register
the [`IncomingWebrtcCallEvent`](./IncomingWebrtcCallEvent) event
handler of [`InfobipRTC`](./InfobipRTC) client, replacing the previously available `IncomingCallEvent` event.
The [`handleIncomingCall`](./InfobipRTC#handle-incoming-call) handler's signature did not change, it now just
handles `IncomingWebrtcCallEvent`, instead of the previous `IncomingCallEvent`

- Receiving a WebRTC call in SDK 1.x

```java
InfobipRTC.handleIncomingCall(
    payload,
    getAplicationContext(),
    new IncomingCallEventListener() {
        @Override
        public void onIncomingCall(IncomingCallEvent incomingCallEvent) {
            IncomingCall incomingCall = incomingCallEvent.getIncomingCall();
            Log.d("WebRTC", "Received an incoming call from:  " + incomingCall.source().identifier() + " " + incomingCall.source().displayIdentifier());
            incomingCall.setEventListener(new DefaultCallEventListener());
            
            incomingCall.accept(); // or incomingCall.decline();
        }
    }
);
```

- Receiving a WebRTC call in SDK 2.0

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
infobipRTC.handleIncomingCall(
    payload,
    getAplicationContext(),
    new IncomingCallEventListener() {
        @Override
        public void onIncomingWebrtcCall(IncomingWebrtcCallEvent incomingWebrtcCallEvent) {
            IncomingWebrtcCall incomingWebrtcCall = incomingWebrtcCallEvent.getIncomingWebrtcCall();
            Log.d("WebRTC", "Received an incoming call from:  " + incomingWebrtcCall.source().identifier() + " " + incomingWebrtcCall.source().displayIdentifier());
            incomingWebrtcCall.setEventListener(new DefaultWebrtcCallEventListener());
            
            incomingWebrtcCall.accept(); // or incomingWebrtcCall.decline();
        }
    }
);
```

Note that
[`getIncomingWebrtcCall`](https://github.com/infobip/infobip-rtc-android/wiki/IncomingWebrtcCallEvent#get-incoming-webrtc-call)
method now returns [`IncomingWebrtcCall`](https://github.com/infobip/infobip-rtc-android/wiki/IncomingWebrtcCall),
instead of the previously returned [`IncomingCall`](https://github.com/infobip/infobip-rtc-android-1.x-deprecated/wiki/Call)
when using [`getIncomingCall`](https://github.com/infobip/infobip-rtc-android-1.x-deprecated/wiki/IncomingCallEvent#get-incoming-call)
method.

\
\
<a name="recording"></a>

## Recording

If you already have [Recording add-on](https://www.infobip.com/docs/voice-and-video/add-ons#recording) enabled on account
level, you can set the recording preferences under `Channels & Numbers > WebRTC > Recording` or control it via `ALWAYS`,
`ON_DEMAND` and `DISABLED` recording flag when [generating the token](https://www.infobip.com/docs/api#programmable-communications/webrtc/generate-webrtc-token)
for the session.

When `ON_DEMAND` flag is used, [`RecordingOptions`](./RecordingOptions) should be passed via
[`WebrtcCallOptions`](./WebrtcCallOptions). Note that [`RecordingOptions`](./RecordingOptions) are different from the previously
available [`RecordingOptions`](https://github.com/infobip/infobip-rtc-android-1.x-deprecated/wiki/RecordingOptions) (1.x).

To determine the expected behaviour when combining any of these three elements, consult the
[`Outcome of the recording`](https://www.infobip.com/docs/voice-and-video/webrtc#recordwebrtc-calls-features) table.

To access recording files, use the available [`API`](https://www.infobip.com/docs/api/channels/voice/calls/files-and-recordings/get-dialogs-recordings)
or [`Portal`](https://portal.infobip.com/apps/voice/recording/dialogs), passing [`call identifier`](./Call#id) as the `callId` parameter.
