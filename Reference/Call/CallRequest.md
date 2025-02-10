- [`String getToken()`](#get-token)
- [`Context getContext()`](#get-context)
- [`String getDestination()`](#get-destination)

\
\
<a name="get-token"></a>

## `getToken()`

### Description

Getter for the `token` field.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - The value of the `token` field, which
  represents the authentication token provided in the request.

### Example

```java
CallPhoneRequest callPhoneRequest = new CallPhoneRequest(obtainToken(), getApplicationContext(), "41793026727", this);
String token = callPhoneRequest.getToken();
```

\
\
<a name="get-context"></a>

## `getContext()`

### Description

Getter for the `context` field.

### Arguments

- `none`

### Returns

- [`Context`](https://developer.android.com/reference/android/content/Context) - The value of the `context` field, which
  represents the Android context provided in the request.

### Example

```java
CallPhoneRequest callPhoneRequest = new CallPhoneRequest(obtainToken(), getApplicationContext(), "41793026727", this);
Context context = callPhoneRequest.getContext();
```

\
\
<a name="get-destination"></a>

## `getDestination()`

### Description

Getter for the `destination` field.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - The value of the `destination` field,
  representing the remote endpoint's identity or phone number to call.

### Example

```java
CallPhoneRequest callPhoneRequest = new CallPhoneRequest(obtainToken(), getApplicationContext(), "41793026727", this);
String destination = callPhoneRequest.getDestination();
```
