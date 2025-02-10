- [`String getId()`](#get-id)
- [`String getName()`](#get-name)
- [`List<Participants> getParticipants()`](#get-participants)
- [`RecordingType getRecordingType()`](#get-recording-type)

\
\
<a name="get-id"></a>

## `getId()`

### Description

Getter for the `id` field.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - The value of the `id` field, which represents a
  unique room call identifier.

\
\
<a name="get-name"></a>

## `getName()`

### Description

Getter for the `name` field.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - The value of the `name` field, which represents
  the room name chosen by the room creator.

\
\
<a name="get-participants"></a>

## `getParticipants()`

### Description

Getter for the `participants` field.

### Arguments

- `none`

### Returns

- [`List<Participant>`](./Participant) - The value of the `participants` field, which represents a list of participants
  already present in the joined room call.

\
\
<a name="get-recording-type"></a>

## `getRecordingType()`

### Description

Getter for the `recordingType` field.

### Arguments

- `none`

### Returns

- [`RecordingType`](./RecordingType) - The value of the `recordingType` field, which represents the recording type
  preference.
