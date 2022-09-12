- [`ErrorCode getErrorCode()`](#get-error-code)

<a name="get-error-code"></a>

## `getErrorCode()`

### Description

Getter for the `errorCode` field.

### Arguments

- `none`

### Returns

- [`ErrorCode`](./ErrorCode) - Value of the `errorCode` field containing the information about the status after leaving
  the conference room.

### Example

```java
DefaultConferenceEventListener conferenceEventListener = new DefaultConferenceEventListener() {
    @Override
    public void onLeft(LeftEvent leftEvent) {
        Log.d("WebRTC", String.format("You have left the conference. Status: %s", leftEvent.getErrorCode().getName()));
    }
};
```
