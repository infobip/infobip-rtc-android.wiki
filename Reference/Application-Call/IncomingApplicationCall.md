# `extends` [`ApplicationCall`](./ApplicationCall)

- [`String from()`](#from)
- [`String fromDisplayName()`](#from-display-name)
- [`void accept()`](#accept)
- [`void accept(ApplicationCallOptions applicationCallOptions)`](#accept-with-call-options)
- [`void decline()`](#decline)
- [`void decline(DeclineOptions declineOptions)`](#decline-with-decline-options)

\
\
<a name="from"></a>

## `from()`

### Description

Returns the identifier of the caller who initiated the call.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - The identifier of the caller.

### Example

```java
IncomingApplicationCallEventListener incomingApplicationCallEventListener = incomingApplicationCallEvent -> {
    IncomingApplicationCall incomingApplicationCall = incomingApplicationCallEvent.getIncomingApplicationCall();
    String from = incomingApplicationCall.from();
    Log.i("InfobipRTC", String.format("Received an incoming application call from: %s", from));
};
```

\
\
<a name="from-display-name"></a>

## `fromDisplayName()`

### Description

Returns the display name of the caller that made the call.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - The display name of the caller in a
  human-readable format.

### Example

```java
IncomingApplicationCallEventListener incomingApplicationCallEventListener = incomingApplicationCallEvent -> {
    IncomingApplicationCall incomingApplicationCall = incomingApplicationCallEvent.getIncomingApplicationCall();
    String displayName = incomingApplicationCall.fromDisplayName();
    Log.i("InfobipRTC", String.format("Received an incoming application call from: %s", displayName));
};
```

\
\
<a name="accept"></a>

## `accept()`

### Description

Accepts an incoming application call, resulting in the call being connected to your application.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```java
IncomingApplicationCallEventListener incomingApplicationCallEventListener = incomingApplicationCallEvent -> {
    IncomingApplicationCall incomingApplicationCall = incomingApplicationCallEvent.getIncomingApplicationCall();
    incomingApplicationCall.setEventListener(new DefaultApplicationCallEventListener());
    incomingApplicationCall.accept();
};
```

\
\
<a name="accept-with-call-options"></a>

## `accept(applicationCallOptions)`

### Description

Accepts an incoming application call, resulting in the call being connected to your application. This method overrides
the default call options, enabling you to accept the call with a different configuration.

### Arguments

- `applicationCallOptions`: [`ApplicationCallOptions`](./ApplicationCallOptions) - The options used to configure the
  call, including parameters such as audio, video, and other settings for the call.

### Returns

- `N/A`

### Example

```java
IncomingApplicationCallEventListener incomingApplicationCallEventListener = incomingApplicationCallEvent -> {
    IncomingApplicationCall incomingApplicationCall = incomingApplicationCallEvent.getIncomingApplicationCall();
    incomingApplicationCall.setEventListener(new DefaultApplicationCallEventListener());
    VideoOptions videoOptions = VideoOptions.builder()
            .cameraOrientation(VideoOptions.CameraOrientation.FRONT)
            .build();
    ApplicationCallOptions options = ApplicationCallOptions.builder()
            .audio(false)
            .video(true)
            .videoOptions(videoOptions)
            .build();
    incomingApplicationCall.accept(options);
};
```

\
\
<a name="decline"></a>

## `decline()`

### Description

Declines an incoming application call.

### Arguments

- `none`

### Returns

- `N/A`

### Example

```java
IncomingApplicationCallEventListener incomingApplicationCallEventListener = incomingApplicationCallEvent -> {
    IncomingApplicationCall incomingApplicationCall = incomingApplicationCallEvent.getIncomingApplicationCall();
    incomingApplicationCall.setEventListener(new DefaultApplicationCallEventListener());
    incomingApplicationCall.decline();
};
```

\
\
<a name="decline-with-decline-options"></a>

## `decline(declineOptions)`

### Description

Declines an incoming call, with the option to decline it on all devices.

### Arguments

- `declineOptions`: [`DeclineOptions`](./DeclineOptions) - An optional setting that allows you to decline an incoming
  call on all devices.

### Returns

- `N/A`

### Example

```java
IncomingApplicationCallEventListener incomingApplicationCallEventListener = incomingApplicationCallEvent -> {
    IncomingApplicationCall incomingApplicationCall = incomingApplicationCallEvent.getIncomingApplicationCall();
    incomingApplicationCall.setEventListener(new DefaultApplicationCallEventListener());
    DeclineOptions declineOptions = DeclineOptions.builder()
            .setDeclineOnAllDevices(true)
            .build();
    incomingApplicationCall.decline(declineOptions);
};
```
