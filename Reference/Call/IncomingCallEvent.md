- [`IncomingCall getIncomingCall()`](#get-incoming-call)
- [`Map<String, String> getCustomData()`](#get-custom-data)

<a name="get-incoming-call"></a>

## `getIncomingCall()`

### Description

Getter for the `incomingCall` field.

### Arguments

- `none`

### Returns

- [`IncomingCall`](./IncomingCall) - Value of the `incomingCall` field representing the incoming call.

### Example

```java
IncomingCallEventListener incomingCallEventListener = incomingCallEvent -> {     
    IncomingCall incomingCall = incomingCallEvent.getIncomingCall();
    Log.d("WebRTC", String.format("Received an incoming call from: %s", incomingCall.source()));
};
```

<a name="get-custom-data"></a>

## `getCustomData()`

### Description

Getter for the `customData` field.

### Arguments

- `none`

### Returns

- [`Map<String, String>`](https://developer.android.com/reference/java/util/Map) - Value of the `customData` field
  representing the additional custom information received with the incoming call.

### Example

```java
IncomingCallEventListener incomingCallEventListener = incomingCallEvent -> {
    Map<String, String> customData = incomingCallEvent.getCustomData();
    Log.d("WebRTC", String.format("Received incoming call with custom data: %s", customData));
};
```
