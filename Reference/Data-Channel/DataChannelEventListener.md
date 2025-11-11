- [`void onTextDelivered(TextDeliveredEvent textDeliveredEvent)`](#on-text-delivered-event)
- [`void onTextReceived(TextReceivedEvent textReceivedEvent)`](#on-text-received-event)
- [`void onBroadcastTextReceived(BroadcastTextReceivedEvent broadcastTextReceivedEvent)`](#on-broadcast-text-received-event)

\
\
<a name="on-text-delivered-event"></a>

## `onTextDelivered(textDeliveredEvent)`

### Description

This callback method is triggered when the previously sent text has been (un)successfully delivered.

### Arguments

- `textDeliveredEvent`: [`TextDeliveredEvent`](./TextDeliveredEvent) - Event object representing the delivered text,
  containing information about the delivery status.

### Returns

- `N/A`

### Example

```java
DataChannelEventListener dataChannelEventListener = new DefaultDataChannelEventListener() {
    @Override
    public void onTextDelivered(TextDeliveredEvent textDeliveredEvent) {
        if (textDeliveredEvent.isDelivered()) {
            Log.d("WebRTC", String.format("Successfully delivered text with id: %s", textDeliveredEvent.getId()));
        } else {
            Log.e("WebRTC", String.format("Failed to deliver text with id: %s", textDeliveredEvent.getId()));
        }
    }
});
```

\
\
<a name="on-text-received-event"></a>

## `onTextReceived(textReceivedEvent)`

### Description

This callback method is triggered when new text is received.

### Arguments

- `textReceivedEvent`: [`TextReceivedEvent`](./TextReceivedEvent) - Event object containing details about the received
  text.

### Returns

- `N/A`

### Example

```java
DataChannelEventListener dataChannelEventListener = new DefaultDataChannelEventListener() {
    @Override
    public void onTextReceived(TextReceivedEvent textReceivedEvent) {
        if (textReceivedEvent.isDirect()) {
            Log.d("WebRTC", String.format("Received direct text from %s: %s", textReceivedEvent.getFrom().identifier(), textReceivedEvent.getText()));
        } else {
            Log.d("WebRTC", String.format("Received text from %s: %s", textReceivedEvent.getFrom().identifier(), textReceivedEvent.getText()));
        }
    }
});
```

\
\
<a name="on-broadcast-text-received-event"></a>

## `onBroadcastTextReceived(broadcastTextReceivedEvent)`

### Description

This callback method is triggered when a broadcasted text message is received. A broadcast is a message sent to all
conference or dialog participants with an open [`DataChannel`](./DataChannel) using API methods
for [conferences](https://www.infobip.com/docs/api/channels/voice/calls/conference-calls/conference-broadcast-webrtc-text)
and [dialogs](https://www.infobip.com/docs/api/channels/voice/calls/dialog-calls/dialog-broadcast-webrtc-text).

> **_Note: This event and its associated Calls API endpoints are deprecated. Please migrate to using the [`MessageReceivedEvent`](./MessageReceivedEvent) instead._**

### Arguments

- `broadcastTextReceivedEvent`: [`BroadcastTextReceivedEvent`](./BroadcastTextReceivedEvent) - Event object containing
  details about the broadcasted text message.

### Returns

- `N/A`

### Example

```java
DataChannelEventListener dataChannelEventListener = new DefaultDataChannelEventListener() {
    @Override
    public void onBroadcastTextReceived(BroadcastTextReceivedEvent broadcastTextReceivedEvent) {
        Log.d("WebRTC", String.format("Received broadcasted text: %s", broadcastTextReceivedEvent.getText()));
    }
});
```
