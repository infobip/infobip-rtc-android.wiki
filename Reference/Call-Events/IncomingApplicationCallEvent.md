- [`IncomingApplicationCall getIncomingApplicationCall()`](#get-incoming-application-call)
- [`Map<String, String> getCustomData()`](#get-custom-data)

\
\
<a name="get-incoming-application-call"></a>

## `IncomingApplicationCall getIncomingApplicationCall()`

### Description

Getter for the `incomingApplicationCall` field.

### Arguments

- `none`

### Returns

- [`IncomingApplicationCall`](./IncomingApplicationCall) -
Value of the `incomingApplicationCall` field representing the incoming application call.

### Example

```java
IncomingApplicationCallEventListener incomingApplicationCallEventListener = incomingApplicationCallEvent -> {     
    IncomingApplicationCall incomingApplicationCall = incomingApplicationCallEvent.getIncomingApplicationCall();
    Log.d("WebRTC", String.format("Received an incoming application call from: %s", incomingApplicationCall.from()));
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

- [`Map<String, String>`](https://developer.android.com/reference/java/util/Map) - Value of the `customData` field
  representing the additional custom information received with the incoming application call.

### Example

```java
IncomingApplicationCallEventListener incomingApplicationCallEventListener = incomingApplicationCallEvent -> {
    Map<String, String> customData = incomingApplicationCallEvent.getCustomData();
    Log.d("WebRTC", String.format("Received incoming application call with custom data: %s", customData));
};
```
