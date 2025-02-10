# `extends` [`WebrtcCall`](./WebrtcCall), [`IncomingCall`](./IncomingCall)

- [`void accept(WebrtcCallOptions webrtcCallOptions)`](#accept-with-call-options)

\
\
<a name="accept-with-call-options"></a>

## `accept(webrtcCallOptions)`

### Description

Accepts an incoming WebRTC call, , which results in both parties receiving
[`CallEstablishedEvent`](./CallEstablishedEvent), after accept is processed by Infobip WebRTC platform. This method
overrides the default call options, enabling you to accept the call with a different configuration.

### Arguments

- `webrtcCallOptions`: [`WebrtcCallOptions`](./WebrtcCallOptions) - The options used to configure the call, including
  parameters such as audio, video, and other settings for the call.

### Returns

- `N/A`

### Example

```java
IncomingCallEventListener incomingCallEventListener = incomingWebrtcCallEvent -> {
    IncomingWebrtcCall incomingWebrtcCall = incomingWebrtcCallEvent.getIncomingWebrtcCall();
    incomingWebrtcCall.setEventListener(new DefaultWebrtcCallEventListener());
    VideoOptions videoOptions = VideoOptions.builder()
            .cameraOrientation(VideoOptions.CameraOrientation.FRONT)
            .build();
    WebrtcCallOptions options = WebrtcCallOptions.builder()
            .audio(false)
            .video(true)
            .videoOptions(videoOptions)
            .build();
    incomingWebrtcCall.accept(options);
};
```
