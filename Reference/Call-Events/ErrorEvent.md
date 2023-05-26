- [`ErrorCode getErrorCode()`](#get-error-code)

\
\
<a name="get-error-code"></a>

## `getErrorCode()`

### Description

Getter for the `errorCode` field.

### Arguments

- `none`

### Returns

- [`ErrorCode`](./ErrorCode) - Value of the `errorCode` field that contains the reason why some action during the
  conference call failed with an error.

### Example

```java
DefaultRoomCallEventListener roomCallEventListener = new DefaultRoomCallEventListener() {
    @Override
    public void onError(ErrorEvent errorEvent) {
        Log.e("WebRTC", String.format("Error: %s.", errorEvent.getErrorCode().getDescription()));
    }
};
```
