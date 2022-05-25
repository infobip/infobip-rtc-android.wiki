- [`ConferenceLeftEvent(ErrorCode errorCode)`](#conference-left-event)
- [`ErrorCode getErrorCode()`](#get-error-code)
\
\
<a name="participant-left-event"></a>

## `ConferenceLeftEvent(Participant participant)`

### Description

Creates a new instance of `ConferenceLeftEvent`.

### Arguments

- `errorCode`: [`ErrorCode`](./ErrorCode) - Represents the error code associated with this event.

### Returns

- `none`
\
\
<a name="get-error-code"></a>

## `ErrorCode getErrorCode()`

### Description

Returns the error code associated with this event.

### Arguments

- `none`

### Returns

- [`ErrorCode`](./ErrorCode) - Value of the `errorCode` field containing the information about the status after leaving
  the conference.
