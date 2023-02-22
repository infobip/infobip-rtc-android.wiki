# `extends` [`WebrtcCall`](./WebrtcCall), [`IncomingCall`](./IncomingCall) 

- [`void accept(WebrtcCallOptions webrtcCallOptions)`](#accept-with-call-options)

\
\
<a name="accept-with-call-options"></a>

## `accept(webrtcCallOptions)`

### Description

Accepts an incoming WebRTC call, which results in both parties receiving [`CallEstablishedEvent`](./CallEstablishedEvent), after accept is processed by Infobip WebRTC platform. This method overrides call options and lets you accept call with different ones.

### Arguments

- `webrtcCallOptions`: [`WebrtcCallOptions`](./WebrtcCallOptions) - Call options.

### Returns

- `N/A`

### Example

```java
WebrtcCallOptions webrtcCallOptions = WebrtcCallOptions.builder().video(true).build();
incomingWebrtcCall.accept(webrtcCallOptions);
```
