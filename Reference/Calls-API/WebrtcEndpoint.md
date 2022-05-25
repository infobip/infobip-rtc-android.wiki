# `extends` [`Endpoint`](./Endpoint)

- [`WebrtcEndpoint(String identifier, String displayIdentifier)`](#webrtc-endpoint-1)
- [`WebrtcEndpoint(String identifier)`](#webrtc-endpoint-2)
\
\
<a name="webrtc-endpoint-1"></a>

## `WebrtcEndpoint(String identity, String displayName)`

### Description

Creates a new instance of `WebrtcEndpoint`.

### Arguments

- `identifier`: [`String`](https://developer.android.com/reference/java/lang/String) - Participants identifier on this endpoint
- `displayIdentifier`: [`String`](https://developer.android.com/reference/java/lang/String) - Participants display identifier on this endpoint

### Returns

- `none`

### Example

```java
WebrtcEndpoint webrtcEndpoint = new WebrtcEndpoint("identifier", "displayIdentifier");
Log.d("WebRTC", "WebrtcEndpoint identifier:  " + webrtcEndpoint.identifier() + " and displayIdentifier: " + webrtcEndpoint.displayIdentifier());
```

\
\
<a name="webrtc-endpoint-2"></a>

## `WebrtcEndpoint(String identity)`

### Description

Creates a new instance of `WebrtcEndpoint`.

### Arguments

- `identifier`: [`String`](https://developer.android.com/reference/java/lang/String) - Participants identifier on this endpoint

### Returns

- `none`

### Example

```java
WebrtcEndpoint webrtcEndpoint = new WebrtcEndpoint("identifier", "displayIdentifier");
Log.d("WebRTC", "WebrtcEndpoint identifier:  " + webrtcEndpoint.identifier() + " and displayIdentifier: " + webrtcEndpoint.displayIdentifier());
```
