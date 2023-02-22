- [`void addSink(VideoRenderer videoRenderer)`](#add-sink)
- [`void removeSink(VideoRenderer videoRenderer)`](#remove-sink)

\
\
<a name="add-sink"></a>

## `addSink(VideoRenderer videoRenderer)`

### Description

Add a video renderer to get video from the video track in `proxy` field.

### Arguments

- `videoRenderer`: [`VideoRenderer`](./VideoRenderer) - Video renderer that receives video.

### Returns

- `N/A`

\
\
<a name="remove-sink"></a>

## `removeSink(VideoRenderer videoRenderer)`

### Description

Remove a video renderer to stop receiving video from the video track in `proxy` field.

### Arguments

- `videoRenderer`: [`VideoRenderer`](./VideoRenderer) - The video renderer that should no longer receive video.

### Returns

- `N/A`
