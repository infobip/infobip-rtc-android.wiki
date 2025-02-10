- [`IncomingWebrtcCall getIncomingWebrtcCall()`](#get-incoming-webrtc-call)
- [`Map<String, String> getCustomData()`](#get-custom-data)

\
\
<a name="get-incoming-webrtc-call"></a>

## `getIncomingWebrtcCall()`

### Description

Getter for the `incomingWebrtcCall` field.

### Arguments

- `none`

### Returns

- [`IncomingWebrtcCall`](./IncomingWebrtcCall) - The value of the `incomingWebrtcCall` field, which represents the
  incoming WebRTC call.

### Example

```java
IncomingCallEventListener incomingCallEventListener = incomingWebrtcCallEvent -> {
    IncomingWebrtcCall incomingWebrtcCall = incomingWebrtcCallEvent.getIncomingWebrtcCall();
};
```

\
\
<a name="get-custom-data"></a>

## `getCustomData()`

### Description

Getter for the `customData` field.

### Arguments

- `none`

### Returns

- [`Map<String, String>`](https://developer.android.com/reference/java/util/Map) - The value of the `customData` field,
  which is defined as an object of key-value string pairs containing custom additional information received with the
  incoming WebRTC call.

### Example

```java
IncomingCallEventListener incomingCallEventListener = incomingWebrtcCallEvent -> {
    Map<String, String> customData = incomingWebrtcCallEvent.getCustomData();
};
```
