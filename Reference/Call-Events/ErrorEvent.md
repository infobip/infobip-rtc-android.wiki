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

- [`ErrorCode`](./ErrorCode) - The value of the `errorCode` field, which contains the reason why some action during the
  conference call failed with an error.

### Example

```java
DefaultRoomCallEventListener roomCallEventListener = new DefaultRoomCallEventListener() {
    @Override
    public void onError(ErrorEvent errorEvent) {
        Log.e("Room", String.format("Error: %s.", errorEvent.getErrorCode().getDescription()));
    }
};
```
