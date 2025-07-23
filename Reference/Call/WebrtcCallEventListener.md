# `extends` [`CallEventListener`](./CallEventListener)

- [`void onCameraVideoAdded(CameraVideoAddedEvent cameraVideoAddedEvent)`](#on-camera-video-added)
- [`void onCameraVideoUpdated(CameraVideoUpdatedEvent cameraVideoUpdatedEvent)`](#on-camera-video-updated)
- [`void onCameraVideoRemoved(CameraVideoRemovedEvent cameraVideoRemovedEvent)`](#on-camera-video-removed)
- [`void onScreenShareAdded(ScreenShareAddedEvent screenShareAddedEvent)`](#on-screen-share-added)
- [`void onScreenShareRemoved(ScreenShareRemovedEvent screenShareRemovedEvent)`](#on-screen-share-removed)
- [`void onRemoteCameraVideoAdded(CameraVideoAddedEvent cameraVideoAddedEvent)`](#on-remote-camera-video-added)
- [`void onRemoteCameraVideoRemoved()`](#on-remote-camera-video-removed)
- [`void onRemoteScreenShareAdded(ScreenShareAddedEvent screenShareAddedEvent)`](#on-remote-screen-share-added)
- [`void onRemoteScreenShareRemoved()`](#on-remote-screen-share-removed)
- [`void onRemoteMuted()`](#on-remote-muted)
- [`void onRemoteUnmuted()`](#on-remote-unmuted)
- [`void onRemoteDisconnected(RemoteDisconnectedEvent remoteDisconnectedEvent)`](#on-remote-disconnected)
- [`void onRemoteReconnected(RemoteReconnectedEvent remoteReconnectedEvent)`](#on-remote-reconnected)

\
\
<a name="on-camera-video-added"></a>

## `onCameraVideoAdded(cameraVideoAddedEvent)`

### Description

This callback method is triggered when a local camera video is added to the call.

### Arguments

- `cameraVideoAddedEvent`: [`CameraVideoAddedEvent`](./CameraVideoAddedEvent) - Event object representing the local
  camera RTC video track.

### Returns

- `N/A`

\
\
<a name="on-camera-video-updated"></a>

## `onCameraVideoUpdated(cameraVideoUpdatedEvent)`

### Description

This callback method is triggered when the local camera video is updated during the call.

### Arguments

- `cameraVideoUpdatedEvent`: [`CameraVideoUpdatedEvent`](./CameraVideoUpdatedEvent) - Event object representing the
  updated local camera RTC video track.

### Returns

- `N/A`

\
\
<a name="on-camera-video-removed"></a>

## `onCameraVideoRemoved(cameraVideoRemovedEvent)`

### Description

This callback method is triggered when the local camera video is removed during the call.

### Arguments

- `cameraVideoRemovedEvent`: [`CameraVideoRemovedEvent`](./CameraVideoRemovedEvent) - Event object representing the
  reason for the removal of the camera video.

### Returns

- `N/A`

\
\
<a name="on-screen-share-added"></a>

## `onScreenShareAdded(screenShareAddedEvent)`

### Description

This callback method is triggered when screen sharing is initiated locally on the call.

### Arguments

- `screenShareAddedEvent`: [`ScreenShareAddedEvent`](./ScreenShareAddedEvent) - Event object representing the screen
  share track added to the call.

### Returns

- `N/A`

\
\
<a name="on-screen-share-removed"></a>

## `onScreenShareRemoved(screenShareRemovedEvent)`

### Description

This callback method is triggered when screen sharing is removed locally from the call.

### Arguments

- `screenShareRemovedEvent`: [`ScreenShareRemovedEvent`](./ScreenShareRemovedEvent) - Event object representing the
  reason for the removal of the screen share.

### Returns

- `N/A`

\
\
<a name="on-remote-camera-video-added"></a>

## `onRemoteCameraVideoAdded(cameraVideoAddedEvent)`

### Description

This callback method is triggered when a remote endpoint adds their camera video to the call.

### Arguments

- `cameraVideoAddedEvent`: [`CameraVideoAddedEvent`](./CameraVideoAddedEvent) - Event object representing the remote
  camera RTC video track.

### Returns

- `N/A`

\
\
<a name="on-remote-camera-video-removed"></a>

## `onRemoteCameraVideoRemoved()`

### Description

This callback method is triggered when a remote endpoint removes their camera video from the call.

### Arguments

- `N/A`

### Returns

- `N/A`

\
\
<a name="on-remote-screen-share-added"></a>

## `onRemoteScreenShareAdded(screenShareAddedEvent)`

### Description

This callback method is triggered when a remote endpoint starts sharing their screen on the call.

### Arguments

- `screenShareAddedEvent`: [`ScreenShareAddedEvent`](./ScreenShareAddedEvent) - Event object representing the remote
  screen share RTC video track.

### Returns

- `N/A`

\
\
<a name="on-remote-screen-share-removed"></a>

## `onRemoteScreenShareRemoved()`

### Description

This callback method is triggered when a remote endpoint stops sharing their screen on the call.

### Arguments

- `N/A`

### Returns

- `N/A`

\
\
<a name="on-remote-muted"></a>

## `onRemoteMuted()`

### Description

This callback method is triggered when a remote endpoint is muted on the call.

### Arguments

- `N/A`

### Returns

- `N/A`

\
\
<a name="on-remote-unmuted"></a>

## `onRemoteUnmuted()`

### Description

This callback method is triggered when a remote endpoint is unmuted on the call.

### Arguments

- `N/A`

### Returns

- `N/A`

\
\
<a name="on-remote-disconnected"></a>

## `onRemoteDisconnected(remoteDisconnectedEvent)`

### Description

This callback method is triggered when a remote endpoint disconnects from the call.

### Arguments

- `remoteDisconnectedEvent`: [`RemoteDisconnectedEvent`](./RemoteDisconnectedEvent) - Event object representing the
  remote user disconnecting.

### Returns

- `N/A`

\
\
<a name="on-remote-reconnected"></a>

## `onRemoteReconnected(remoteReconnectedEvent)`

### Description

This callback method is triggered when a remote endpoint reconnects to the call.

### Arguments

- `remoteReconnectedEvent`: [`RemoteReconnectedEvent`](./RemoteReconnectedEvent) - Event object representing the remote
  user reconnecting.

### Returns

- `N/A`
