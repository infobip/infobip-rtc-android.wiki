# `extends` [`Endpoint`](./Endpoint)

- [`SipEndpoint(String username)`](#sip-endpoint)
\
\
<a name="sip-endpoint"></a>

## `SipEndpoint(String username)`

### Description

Creates a new instance of `SipEndpoint`.

### Arguments

- `username`: [`String`](https://developer.android.com/reference/java/lang/String) - Participants username on this endpoint

### Returns

- `none`

### Example

```java
SipEndpoint sipEndpoint = new SipEndpoint("username");
Log.d("WebRTC", "SipEndpoint identifier:  " + sipEndpoint.identifier() + " and displayIdentifier: " + sipEndpoint.displayIdentifier());
```
