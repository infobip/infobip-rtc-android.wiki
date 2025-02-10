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

- [`String`](https://developer.android.com/reference/java/lang/String) - The value of the `text` field, which represents
  the received text.

### Example

```java
DataChannelEventListener dataChannelEventListener = new DefaultDataChannelEventListener() {
    @Override
    public void onTextReceived(TextReceivedEvent textReceivedEvent) {
        String text = textReceivedEvent.getText();
    }
};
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

- [`Endpoint`](./Endpoint) - The value of the `from` field, which represents the endpoint from which the received text
  was sent.

### Example

```java
DataChannelEventListener dataChannelEventListener = new DefaultDataChannelEventListener() {
    @Override
    public void onTextReceived(TextReceivedEvent textReceivedEvent) {
        Endpoint from = textReceivedEvent.getFrom();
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

- [`Date`](https://developer.android.com/reference/java/util/Date) - The value of the `date` field, which represents the
  time when the text was received.

### Example

```java
DataChannelEventListener dataChannelEventListener = new DefaultDataChannelEventListener() {
    @Override
    public void onTextReceived(TextReceivedEvent textReceivedEvent) {
        Date date = textReceivedEvent.getDate();
    }
};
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

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - The value of the `direct` field, indicating
  whether the received text was sent directly to its recipient or to all participants. If `true`, the text was sent
  directly, otherwise it was sent to everyone in the call.

### Example

```java
DataChannelEventListener dataChannelEventListener = new DefaultDataChannelEventListener() {
    @Override
    public void onTextReceived(TextReceivedEvent textReceivedEvent) {
        boolean isDirect = textReceivedEvent.isDirect();
    }
};
```
