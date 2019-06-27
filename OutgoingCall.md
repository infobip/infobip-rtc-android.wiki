# `extends` [`Call`](./Call)

* [`String destination()`](#destination)

<a name="destination"></a>
## `destination()`

### Description
Returns destination which was called.

### Arguments
none

### Returns
[`String`](https://developer.android.com/reference/java/lang/String) - Destination to which call was placed.

### Example
```
String token = obtainToken();
CallRequest callRequest = new CallRequest(
    token,
    getApplicationContext(),
    "Alice",
    new DefaultCallEventListener()
);

OutgoingCall call = InfobipRTC.call(callRequest);
Toast.makeText(getApplicationContext(), "Destination: " + call.destination(), Toast.LENGTH_LONG);
```
