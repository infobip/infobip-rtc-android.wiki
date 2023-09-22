- [`String getText()`](#get-text)
- [`Endpoint getFrom()`](#get-from)
- [`Date getDate()`](#get-date)
- [`boolean isDirect()`](#is-direct)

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
    public void onTextReceived(TextReceivedEvent textReceivedEvent) {   
        String text = textReceivedEvent.getText();
    }
});
```

\
\
<a name="get-from"></a>

## `getFrom()`

### Description

Getter for the `from` field.

### Arguments

- `none`

### Returns

- [`Endpoint`](./Endpoint) - Value of the `from` field representing the endpoint which the received text was sent from.

### Example

```java
DataChannelEventListener dataChannelEventListener = new DefaultDataChannelEventListener() {
    @Override
    public void onTextReceived(TextReceivedEvent textReceivedEvent) {   
        Endpoint from = textReceivedEvent.getFrom();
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
    public void onTextReceived(TextReceivedEvent textReceivedEvent) {
        Date date = textReceivedEvent.getDate();
    }
});
```

\
\
<a name="is-direct"></a>

## `isDirect()`

### Description

Getter for the `direct` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Value of the `direct` field indicating
  whether the received text has been sent directly to its recipient or it has been sent to all participants. If `true`,
  the text has been sent directly, otherwise it has been sent to everyone in the call.

### Example

```java
DataChannelEventListener dataChannelEventListener = new DefaultDataChannelEventListener() {
    @Override
    public void onTextReceived(TextReceivedEvent textReceivedEvent) {
        boolean isDirect = textReceivedEvent.isDirect();
    }
});
```