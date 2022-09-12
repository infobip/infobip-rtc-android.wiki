- [`CallEstablishedEvent(RTCVideoTrack localRTCVideoTrack, RTCVideoTrack remoteRTCVideoTrack)`](#call-established-event)
- [`RTCVideoTrack getLocalRTCVideoTrack()`](#get-local-rtc-video-track)
- [`RTCVideoTrack getRemoteRTCVideoTrack()`](#get-remote-rtc-video-track)

<a name="call-established-event"></a>

## `CallEstablishedEvent(RTCVideoTrack localRTCVideoTrack, RTCVideoTrack remoteRTCVideoTrack)`

### Description

Creates a new instance of `CallEstablishedEvent` which contains data relevant to
establishing a call. Contains local and remote RTC video track data.

### Arguments

- `localRTCVideoTrack`: [`RTCVideoTrack`](./RTCVideoTrack) - Representing local video.
- `remoteRTCVideoTrack`: [`RTCVideoTrack`](./RTCVideoTrack) - Representing remote video.

### Returns

- [`CallEstablishedEvent`](./CallEstablishedEvent) - Created instance.

<a name="get-local-rtc-video-track"></a>

## `RTCVideoTrack getLocalRTCVideoTrack()`

### Description

Getter for `localRTCVideoTrack` field.

### Arguments

- `none`

### Returns

- [`RTCVideoTrack`](./RTCVideoTrack) - value of `localRTCVideoTrack` field.

<a name="get-remote-rtc-video-track"></a>

## `RTCVideoTrack getRemoteRTCVideoTrack()`

### Description

Getter for `remoteRTCVideoTrack` field.

### Arguments

- `none`

### Returns

- [`RTCVideoTrack`](./RTCVideoTrack) - value of `remoteRTCVideoTrack` field.
