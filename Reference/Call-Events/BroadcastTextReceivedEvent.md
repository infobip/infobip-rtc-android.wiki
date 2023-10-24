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

- [`String`](https://developer.android.com/reference/java/lang/String) - Value of the `text` field representing the
  received text.

### Example

```java
DataChannelEventListener dataChannelEventListener = new DefaultDataChannelEventListener() {
    @Override
    public void onBroadcastTextReceived(BroadcastTextReceivedEvent broadcastTextReceivedEvent) {   
        String text = broadcastTextReceivedEvent.getText();
    }
});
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

- [`Date`](https://developer.android.com/reference/java/util/Date) - Value of the `date` field representing the time
  which the text has been received at.

### Example

```java
DataChannelEventListener dataChannelEventListener = new DefaultDataChannelEventListener() {
    @Override
    public void onBroadcastTextReceived(BroadcastTextReceivedEvent broadcastTextReceivedEvent) {
        Date date = broadcastTextReceivedEvent.getDate();
    }
});
```
