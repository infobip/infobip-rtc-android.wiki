- [`ParticipantState getState()`](#get-state)
- [`ParticipantMedia getMedia()`](#get-media)
- [`Endpoint getEndpoint()`](#get-endpoint)
- [`boolean isDisconnected()`](#is-disconnected)

\
\
<a name="get-state"></a>

## `getState()`

### Description

Getter for the `state` field.

### Arguments

- `none`

### Returns

- [`ParticipantState`](./ParticipantState) - The value of the `state` field, which represents the state of the
  participant in the call.

\
\
<a name="get-media"></a>

## `getMedia()`

### Description

Getter for the `media` field.

### Arguments

- `none`

### Returns

- [`ParticipantMedia`](./ParticipantMedia) - The value of the `media` field, which represents the media the participant
  has in the call.

\
\
<a name="get-endpoint"></a>

## `getEndpoint()`

### Description

Getter for the `endpoint` field.

### Arguments

- `none`

### Returns

- [`Endpoint`](./Endpoint) - The value of the `endpoint` field, which represents the endpoint the participant is using
  to participate in the call.

\
\
<a name="is-disconnected"></a>

## `isDisconnected()`

### Description

Getter for the `disconnected` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - The value of the `disconnected` field, which
  indicates whether the participant is currently disconnected in the call. The value is `true` if the participant is
  disconnected, otherwise `false`.
