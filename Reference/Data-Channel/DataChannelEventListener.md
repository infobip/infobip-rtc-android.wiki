- [`void onTextDelivered(TextDeliveredEvent textDeliveredEvent)`](#on-text-delivered-event)
- [`void onTextReceived(TextReceivedEvent textReceivedEvent)`](#on-text-received-event)
- [`void onBroadcastTextReceived(BroadcastTextReceivedEvent broadcastTextReceivedEvent)`](#on-broadcast-text-received-event)

\
\
<a name="on-text-delivered-event"></a>

## `onTextDelivered(textDeliveredEvent)`

### Description

Method that is triggered when the previously sent text has been (un)successfully delivered.

### Arguments

- `textDeliveredEvent`: [`TextDeliveredEvent`](./TextDeliveredEvent) - Event instance containing additional information
  about the delivered text.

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

Method that is triggered when the new text has been received.

### Arguments

- `textReceivedEvent`: [`TextReceivedEvent`](./TextReceivedEvent) - Event instance containing additional information
  about the received text.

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

Method triggered when a broadcast has been received. A broadcast is a message that is
sent to all conference or dialog participants with an open [`DataChannel`](./DataChannel) by invoking
Calls API methods for [conferences](https://www.infobip.com/docs/api/channels/voice/calls/conference-calls/conference-broadcast-webrtc-text)
and [dialogs](https://www.infobip.com/docs/api/channels/voice/calls/dialog-calls/dialog-broadcast-webrtc-text) respectively.

### Arguments

- `broadcastTextReceivedEvent`: [`BroadcastTextReceivedEvent`](./BroadcastTextReceivedEvent) - Event instance containing additional information
  about the received broadcasted text.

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
