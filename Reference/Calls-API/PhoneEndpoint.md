# `extends` [`Endpoint`](./Endpoint)

- [`PhoneEndpoint(String phoneNumber)`](#phone-endpoint)
\
\
<a name="phone-endpoint"></a>

## `PhoneEndpoint(String phoneNumber)`

### Description

Creates a new instance of `PhoneEndpoint`.

### Arguments

- `phoneNumber`: [`String`](https://developer.android.com/reference/java/lang/String) - Participants phone number on this endpoint

### Returns

- `none`

### Example

```java
PhoneEndpoint phoneEndpoint = new PhoneEndpoint("phoneNumber");
Log.d("WebRTC", "PhoneEndpoint identifier:  " + phoneEndpoint.identifier() + " and displayIdentifier: " + phoneEndpoint.displayIdentifier());
```
