- [`ConferenceLeftEvent(ErrorCode errorCode)`](#conference-left-event)
- [`ErrorCode getErrorCode()`](#get-error-code)
\
\
<a name="conference-left-event"></a>

## `ConferenceLeftEvent(Participant participant)`

### Description

Creates a new instance of `ConferenceLeftEvent` which contains data about the manner in which the conference has been left.
Contains data about the error code that the conference has been left with, be it no error or other.

### Arguments

- `errorCode`: [`ErrorCode`](./ErrorCode) - Represents the error code that the conference was left with.

### Returns

- `none`
\
\
<a name="get-error-code"></a>

## `ErrorCode getErrorCode()`

### Description

Returns the error code that the conference was left with.

### Arguments

- `none`

### Returns

- [`ErrorCode`](./ErrorCode) - Value of the `errorCode` field containing the information about the status after leaving
  the conference.
