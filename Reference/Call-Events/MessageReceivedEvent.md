- [`String getMessage()`](#get-message)

\
\
<a name="get-message"></a>

## `getMessage()`

### Description

Getter for the `message` field.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - The value of the `message` field, which represents
  the received message.

### Example

```java
ApplicationCallEventListener applicationCallEventListener = new DefaultApplicationCallEventListener() {
    @Override
    public void onMessageReceived(MessageReceivedEvent messageReceivedEvent) {
        String message = messageReceivedEvent.getMessage();
    }
};
```
