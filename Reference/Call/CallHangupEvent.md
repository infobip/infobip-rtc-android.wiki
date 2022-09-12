- [`CallHangupEvent(ErrorCode errorCode)`](#call-hangup-event)
- [`ErrorCode getErrorCode()`](#get-error-code)

<a name="call-hangup-event"></a>

## `CallHangupEvent(errorCode)`

### Description

Creates a new instance of `CallHangupEvent` which contains data relevant to the hangup.
Contains data about the hangup error code, which informs if the call ended without an error or with a certain error (depending on the code).

### Arguments

- `errorCode`: [`ErrorCode`](./ErrorCode) - Error code that describes why call hung up.

### Returns

- [`CallHangupEvent`](./CallHangupEvent) - Created instance.

<a name="get-error-code"></a>

## `getErrorCode()`

### Description

Getter for `errorCode` field.

### Arguments

- `none`

### Returns

- [`ErrorCode`](./ErrorCode) - Value of `errorCode` field.
