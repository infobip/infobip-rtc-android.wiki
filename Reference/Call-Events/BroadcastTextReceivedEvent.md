- [`String getText()`](#get-text)
- [`Date getDate()`](#get-date)

\
\
<a name="get-text"></a>

## `getText()`

### Description

Getter for the `text` field.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - The value of the `text` field, which represents
  the received text.

### Example

```java
DataChannelEventListener dataChannelEventListener = new DefaultDataChannelEventListener() {
    @Override
    public void onBroadcastTextReceived(BroadcastTextReceivedEvent broadcastTextReceivedEvent) {
        String text = broadcastTextReceivedEvent.getText();
    }
};
```

\
\
<a name="get-date"></a>

## `getDate()`

### Description

Getter for the `date` field.

### Arguments

- `none`

### Returns

- [`Date`](https://developer.android.com/reference/java/util/Date) - The value of the `date` field, representing the
  time the text was received.

### Example

```java
DataChannelEventListener dataChannelEventListener = new DefaultDataChannelEventListener() {
    @Override
    public void onBroadcastTextReceived(BroadcastTextReceivedEvent broadcastTextReceivedEvent) {
        Date date = broadcastTextReceivedEvent.getDate();
    }
};
```
