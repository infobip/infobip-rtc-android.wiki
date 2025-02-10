- [`void onIncomingApplicationCall(IncomingApplicationCallEvent incomingApplicationCallEvent)`](#on-incoming-application-call)

\
\
<a name="on-incoming-application-call"></a>

## `onIncomingApplicationCall(incomingCallEvent)`

### Description

This callback method is triggered when an incoming application call is received.

### Arguments

- `incomingApplicationCallEvent`: [`IncomingApplicationCallEvent`](./IncomingApplicationCallEvent) - Event object
  containing the received incoming application call, along with any associated custom data.

### Returns

- `N/A`

### Example

```java
IncomingApplicationCallEventListener incomingApplicationCallEventListener = incomingApplicationCallEvent -> {
    IncomingApplicationCall incomingApplicationCall = incomingApplicationCallEvent.getIncomingApplicationCall();
    Map<String, String> customData = incomingApplicationCallEvent.getCustomData();
};
```
