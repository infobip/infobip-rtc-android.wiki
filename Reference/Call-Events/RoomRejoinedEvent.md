- [`String getId()`](#get-id)
- [`String getName()`](#get-name)
- [`List<Participants> getParticipants()`](#get-participants)

\
\
<a name="get-id"></a>

## `getId()`

### Description

Returns the id of the rejoined room.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Value of the `id` field representing a unique
  room call identifier

\
\
<a name="get-name"></a>

## `getName()`

### Description

Returns the name of the room that was rejoined.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Value of the `name` field representing a room
  name chosen by a room creator.

\
\
<a name="get-participants"></a>

## `getParticipants()`

### Description

Returns the list of participants already present in the room call.

### Arguments

- `none`

### Returns

- [`List<Participant>`](./Participant) - Value of the `participants` field representing a list of participants
  already present in the rejoined room call.
