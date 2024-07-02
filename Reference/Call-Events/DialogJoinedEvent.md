- [`String getId()`](#get-id)
- [`Participant getRemote()`](#get-remote)
- [`RecordingType getRecordingType()`](#get-recording-type)

\
\
<a name="get-id"></a>

## `getId()`

### Description

Returns the id of the joined dialog.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Represents the id of the dialog that was
  joined, for which this event has been received.

\
\
<a name="get-remote"></a>

## `getRemote()`

### Description

Returns the remote participant of the dialog.

### Arguments

- `none`

### Returns

- [`Participant`](./Participant) - Represents the remote participant of the dialog, for which this event has been
  received.

\
\
<a name="get-recording-type"></a>

## `getRecordingType()`

### Description

Returns the recording type with which the dialog was joined.

### Arguments

- `none`

### Returns

- [`RecordingType`](./RecordingType) - Value of the `recordingType` field representing recording type preference.
