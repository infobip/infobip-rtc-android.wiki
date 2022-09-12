- [`CallErrorEvent(ErrorCode errorCode)`](#call-error-event)
- [`ErrorCode getReason()`](#get-reason)

<a name="call-error-event"></a>

## `CallErrorEvent(errorCode)`

### Description

Creates a new instance of `CallErrorEvent`.

### Arguments

- `errorCode`: [`ErrorCode`](./ErrorCode) - Error code that describes what caused call to fail.

### Returns

- [`CallErrorEvent`](./CallErrorEvent) - Created instance.

<a name="get-reason"></a>

## `getReason()`

### Description

Getter for `errorCode` field.

### Arguments

- `none`

### Returns

- [`ErrorCode`](./ErrorCode) - Value of `errorCode` field.
