- [`ParticipantMedia(Audio audio)`](#participant-media-1)
- [`ParticipantMedia()`](#participant-media-2)
- [`Audio getAudio()`](#get-audio)
\
\
<a name="participant-media-1"></a>

## `ParticipantMedia(Audio audio)`

### Description

Creates a new instance of `ParticipantMedia` with the sent `audio` information.

### Arguments

- `audio`: [`Audio`](./Audio) - Represents audio information about the participant.

### Returns

- `none`

### Example

```java
Audio audio = new Audio(true, false);
ParticipantMedia participantMedia = new ParticipantMedia(audio);
Log.d("WebRTC", "Participant media audio muted: " + participantMedia.getAudio().getMuted() + ", participant media audio deafened: " + participantMedia.getAudio().getDeaf());
```

\
\
<a name="participant-media-2"></a>

## `ParticipantMedia()`

### Description

Creates a new instance of `ParticipantMedia` with `audio` set to [`Audio(false, false)`](./Audio#audio).

### Arguments

- `none`

### Returns

- `none`

### Example

```java
ParticipantMedia participantMedia = new ParticipantMedia();
Log.d("WebRTC", "Participant media audio muted: " + participantMedia.getAudio().getMuted() + ", participant media audio deafened: " + participantMedia.getAudio().getDeaf());
```

\
\
<a name="get-audio"></a>

## `Audio getAudio()`

### Description

Returns the value of the participant's audio information as an [`Audio`](./Audio) object.

### Arguments

- `none`

### Returns

- [`Audio`](./Audio) -
Represents audio information about the participant.

### Example

```java
Audio audio = new Audio(true, false);
ParticipantMedia participantMedia = new ParticipantMedia(audio);
Log.d("WebRTC", "Participant media audio muted: " + participantMedia.getAudio().getMuted() + ", participant media audio deafened: " + participantMedia.getAudio().getDeaf());
```
