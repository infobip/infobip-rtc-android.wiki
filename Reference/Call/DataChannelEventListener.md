- [`void onTextDelivered(TextDeliveredEvent textDeliveredEvent)`](#on-text-delivered-event)
- [`void onTextReceived(TextReceivedEvent textReceivedEvent)`](#on-text-received-event)

\
\
<a name="on-text-delivered-event"></a>

## `onTextDelivered(textDeliveredEvent)`

### Description

Method that is triggered when the previously sent text has been (un)successfully delivered.

### Arguments

- `textDeliveredEvent`: [`TextDeliveredEvent`](./TextDeliveredEvent) - Event instance containing
  additional information about the delivered text.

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