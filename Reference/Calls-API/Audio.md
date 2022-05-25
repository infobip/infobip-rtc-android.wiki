- [`Audio(Boolean muted, Boolean deaf)`](#audio)
- [`Boolean getMuted()`](#get-muted)
- [`void setMuted(Boolean muted)`](#set-muted)
- [`Boolean getDeaf()`](#get-deaf)
- [`void setDeaf(Boolean deaf)`](#set-deaf)
\
\
<a name="audio"></a>

## `Audio(Boolean muted, Boolean deaf)`

### Description

Creates a new instance of `Audio`.

### Arguments

- `muted`: [`Boolean`](https://developer.android.com/reference/java/lang/Boolean) - Represents if the participant is muted.
- `deaf`: [`Boolean`](https://developer.android.com/reference/java/lang/Boolean) - Represents if participant's audio is deafened.

### Returns

- `none`

### Example

```java
Audio audio = new Audio(true, false);
Log.d("WebRTC", "Audio muted: " + audio.getMuted() + ", audio deafened: " + audio.getDeaf());
```

\
\
<a name="get-muted"></a>

## `Boolean getMuted()`

### Description

Returns the status of the participant being muted.

### Arguments

- `none`

### Returns

- [`Boolean`](https://developer.android.com/reference/java/lang/Boolean) -
Represents if the participant is muted. `true` if participant is muted, otherwise `false`.

### Example

```java
Audio audio = new Audio(true, false);
Log.d("WebRTC", "Audio muted: " + audio.getMuted());
```

\
\
<a name="set-muted"></a>

## `void setMuted()`

### Description

Sets the status of the participant being muted.

### Arguments

- [`Boolean`](https://developer.android.com/reference/java/lang/Boolean) -
Represents if the participant is muted. `true` if participant is muted, otherwise `false`.

### Returns

- `none`

### Example

```java
Audio audio = new Audio(true, false);
audio.setMuted(false);
Log.d("WebRTC", "Audio muted: " + audio.getMuted());
```

\
\
<a name="get-deaf"></a>

## `Boolean getDeaf()`

### Description

Returns the status of the participant's audio being deafened.

### Arguments

- `none`

### Returns

- [`Boolean`](https://developer.android.com/reference/java/lang/Boolean) -
Represents if the participant's audio is deafened. `true` if participant is deafened, otherwise `false`.

### Example

```java
Audio audio = new Audio(true, false);
Log.d("WebRTC", "Audio deafened: " + audio.getDeaf());
```

\
\
<a name="set-deaf"></a>

## `void setDeaf()`

### Description

Sets the status of the participant's audio being deafened.

### Arguments

- [`Boolean`](https://developer.android.com/reference/java/lang/Boolean) -
Represents if the participant's audio is deafened. `true` if participant is deafened, otherwise `false`.

### Returns

- `none`

### Example

```java
Audio audio = new Audio(true, false);
audio.setDeaf(true);
Log.d("WebRTC", "Audio deafened: " + audio.getDeaf());
```
