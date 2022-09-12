- [`ConferenceJoinedEvent(String id, String name, List<Participant> participants)`](#conference-joined-event)
- [`String getId()`](#get-id)
- [`String getName()`](#get-name)
- [`List<Participant> getParticipants()`](#get-participants)
\
\
<a name="conference-joined-event"></a>

## `ConferenceJoinedEvent(Participant participant)`

### Description

Creates a new instance of `ConferenceJoinedEvent` which contains data about the conference that has been joined.
Contains data about the conference id, name, and the participants already inside the conference.

### Arguments

- `id`: [`String`](https://developer.android.com/reference/java/lang/String) - Represents the id of the conference that was joined, for
which this event has been received.
- `name`: [`String`](https://developer.android.com/reference/java/lang/String) - Represents the name of the conference that has been
joined, for which this event has been received.
- `participants`: [`List<Participant>`](./Participant) - Represents the list of participants already inside of the conference,
for which this event has been received.

### Returns

- `none`
\
\
<a name="get-id"></a>

## `String getId()`

### Description

Returns the id of the joined conference.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Represents the id of the conference that was joined, for
which this event has been received.

\
\
<a name="get-name"></a>

## `String getName()`

### Description

Returns the name of the conference that was joined.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Represents the name of the conference that has been
joined, for which this event has been received.

\
\
<a name="get-participants"></a>

## `List<Participant> getParticipants()`

### Description

Returns the list of participants already inside of the conference

### Arguments

- `none`

### Returns

- [`List<Participant>`](./Participant) - Represents the list of participants already inside of the
conference, for which this event has been received.
