- [`void onSendSuccess(String id)`](#on-send-success)
- [`void onSendFailure(ErrorCode errorCode)`](#on-send-failure)

\
\
<a name="on-send-success"></a>

## `onSendSuccess(id)`

### Description

Method that is triggered when sending text was successful.

### Arguments

- `id`: [`String`](https://developer.android.com/reference/java/lang/String) - Value representing a unique text
  identifier.

### Returns

- `N/A`

### Example

```java
SendTextListener sendTextListener = new SendTextListener() {
    @Override
    public void onSendSuccess(String id) {
        Log.d("WebRTC", String.format("Successfully sent text with id: %s", id));
    }

    @Override
    public void onSendFailure(ErrorCode errorCode) {
    }
}
```

\
\
<a name="on-send-failure"></a>

## `onSendFailure(errorCode)`

### Description

Method that is triggered when sending text failed with an error.

### Arguments

- `errorCode`: [`ErrorCode`](./ErrorCode) - Object containing the reason why sending text has failed.

### Returns

- `N/A`

### Example

```java
SendTextListener sendTextListener = new SendTextListener() {
    @Override
    public void onSendSuccess(String id) {
    }

    @Override
    public void onSendFailure(ErrorCode errorCode) {
        Log.e("WebRTC", String.format("Error occurred when sending message: %s.", errorCode.getDescription()));
    }
}
```