- [`IncomingWebrtcCall getIncomingWebrtcCall()`](#get-incoming-webrtc-call)
- [`Map<String, String> getCustomData()`](#custom-data)

\
\
<a name="get-incoming-webrtc-call"></a>

## `IncomingWebrtcCall getIncomingWebrtcCall()`

### Description

Getter for the `incomingWebrtcCall` field.

### Arguments

- `none`

### Returns

- [`IncomingWebrtcCall`](./IncomingWebrtcCall) - Value of the `incomingWebrtcCall` field representing the incoming WebRTC call.

### Example

```java
IncomingCallEventListener incomingCallEventListener = incomingWebrtcCallEvent -> {     
    IncomingWebrtcCall incomingWebrtcCall = incomingWebrtcCallEvent.getIncomingWebrtcCall();
    Log.d("WebRTC", String.format("Received an incoming WebRTC call from: %s", incomingWebrtcCall.source().identifier()));
};
```

\
\
<a name="get-custom-data"></a>

## `Map<String, String> getCustomData()`

### Description

Getter for the `customData` field.

### Arguments

- `none`

### Returns

- [`Map<String, String>`](https://developer.android.com/reference/java/util/Map) - Value of the `customData` field, defined as an object of key-value string pairs, containing custom additional information received with the incoming WebRTC call.

### Example

```java
IncomingCallEventListener incomingCallEventListener = incomingWebrtcCallEvent -> {
    Map<String, String> customData = incomingWebrtcCallEvent.getCustomData();
    Log.d("WebRTC", String.format("Received incoming WebRTC call with custom data: %s", customData));
};
```
