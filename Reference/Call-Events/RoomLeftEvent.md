- [`ErrorCode getErrorCode()`](#get-error-code)
- [`TotalMediaStats getTotalMediaStats()`](#get-total-media-stats)

\
\
<a name="get-error-code"></a>

## `getErrorCode()`

### Description

Returns the error code that the room was left with.

### Arguments

- `none`

### Returns

- [`ErrorCode`](./ErrorCode) - Value of the `errorCode` field containing the information about the status after leaving 
  the room.

\
\
<a name="get-total-media-stats"></a>

## `getTotalMediaStats()`

### Description

Returns the total media stats for the room that was left.

### Arguments

- `none`

### Returns

- [`TotalMediaStats`](./TotalMediaStats) - Value of the `totalMediaStats` field containing the summary of the
  media stats collected for the duration of the call.