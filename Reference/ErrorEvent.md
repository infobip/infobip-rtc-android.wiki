- [`ErrorCode getErrorCode()`](#get-error-code)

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
DefaultConferenceEventListener conferenceEventListener = new DefaultConferenceEventListener() {
    @Override
    public void onError(ErrorEvent errorEvent) {
        Log.d("WebRTC", String.format("Conference error: %s.", errorEvent.getErrorCode().getDescription()));
    }
};
```
