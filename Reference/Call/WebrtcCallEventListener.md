# `extends` [`CallEventListener`](./CallEventListener)

- [`void onCameraVideoAdded(CameraVideoAddedEvent cameraVideoAddedEvent)`](#on-camera-video-added)
- [`void onCameraVideoUpdated(CameraVideoUpdatedEvent cameraVideoUpdatedEvent)`](#on-camera-video-updated)
- [`void onCameraVideoRemoved()`](#on-camera-video-removed)
- [`void onScreenShareAdded(ScreenShareAddedEvent screenShareAddedEvent)`](#on-screen-share-added)
- [`void onScreenShareRemoved(ScreenShareRemovedEvent screenShareRemovedEvent)`](#on-screen-share-removed)
- [`void onRemoteCameraVideoAdded(CameraVideoAddedEvent cameraVideoAddedEvent)`](#on-camera-video-added)
- [`void onRemoteCameraVideoRemoved()`](#on-camera-video-removed)
- [`void onRemoteScreenShareAdded(ScreenShareAddedEvent screenShareAddedEvent)`](#on-screen-share-added)
- [`void onRemoteScreenShareRemoved()`](#on-screen-share-removed)
- [`void onRemoteMuted()`](#on-remote-muted)
- [`void onRemoteUnmuted()`](#on-remote-unmuted)
- [`void onCallRecordingStarted(CallRecordingStartedEvent callRecordingStartedEvent)`](#on-call-recording-started)

\
\
<a name="on-camera-video-added"></a>

## `onCameraVideoAdded(cameraVideoAddedEvent)`

### Description

Method that is triggered when camera video has been added locally on a call.

### Arguments

- `cameraVideoAddedEvent`: [`CameraVideoAddedEvent`](./CameraVideoAddedEvent) - Event instance which contains the local camera RTC video track.

### Returns

- `N/A`

\
\
<a name="on-camera-video-updated"></a>

## `onCameraVideoUpdated(cameraVideoUpdatedEvent)`

### Description

Method that is triggered when camera video has been updated (in any way changed) locally on a call.

### Arguments

- `cameraVideoUpdatedEvent`: [`CameraVideoUpdatedEvent`](./CameraVideoUpdatedEvent) - Event instance which contains the updated local camera RTC video track.

### Returns

- `N/A`

\
\
<a name="on-camera-video-removed"></a>

## `onCameraVideoRemoved()`

### Description

Method that is triggered when camera video has been removed locally on a call.

### Arguments

- `none`

### Returns

- `N/A`

\
\
<a name="on-screen-share-added"></a>

## `onScreenShareAdded(screenShareAddedEvent)`

### Description

Method that is triggered when screen sharing has been started locally on a call.

### Arguments

- `screenShareAddedEvent`: [`ScreenShareAddedEvent`](./ScreenShareAddedEvent) - Event instance which contains the local screen share RTC video track.

### Returns

- `N/A`

\
\
<a name="on-screen-share-removed"></a>

## `onScreenShareRemoved(screenShareRemovedEvent)`

### Description

Method that is triggered when screen sharing has been stopped locally on a call.

### Arguments

- `screenShareRemovedEvent`: [`ScreenShareRemovedEvent`](./ScreenShareRemovedEvent) - Event instance which contains the
  reason for the screenshare removal.

### Returns

- `N/A`

\
\
<a name="on-remote-camera-video-added"></a>

## `onRemoteCameraVideoAdded(cameraVideoAddedEvent)`

### Description

Method that is triggered when the remote user has added their camera video to the call.

### Arguments

- `cameraVideoAddedEvent`: [`CameraVideoAddedEvent`](./CameraVideoAddedEvent) - Event instance which contains the remote camera RTC video track.

### Returns

- `N/A`

\
\
<a name="on-remote-camera-video-removed"></a>

## `onRemoteCameraVideoRemoved()`

### Description

Method that is triggered when the remote user has removed their camera video from the call.

### Arguments

- `none`

### Returns

- `N/A`

\
\
<a name="on-remote-screen-share-added"></a>

## `onRemoteScreenShareAdded(screenShareAddedEvent)`

### Description

Method that is triggered when the remote user has shared their screen in the call.

### Arguments

- `screenShareAddedEvent`: [`ScreenShareAddedEvent`](./ScreenShareAddedEvent) - Event instance which contains the remote screen share RTC video track.

### Returns

- `N/A`

\
\
<a name="on-remote-screen-share-removed"></a>

## `onRemoteScreenShareRemoved()`

### Description

Method that is triggered when the remote participant has removed their shared screen from the call.

### Arguments

- `none`

### Returns

- `N/A`

\
\
<a name="on-remote-muted"></a>

## `onRemoteMuted()`

### Description

Method that is triggered when the remote user has been muted in the call.

### Arguments

- `none`

### Returns

- `N/A`

\
\
<a name="on-remote-unmuted"></a>

## `onRemoteUnmuted()`

### Description

Method that is triggered when the remote user has been unmuted in the call.

### Arguments

- `none`

### Returns

- `N/A`

\
\
<a name="on-call-recording-started"></a>

## `onCallRecordingStarted(callRecordingStartedEvent)`

### Description

Method that is triggered when the call recording has been started.

### Arguments

- `callRecordingStartedEvent`: [`CallRecordingStartedEvent`](./CallRecordingStartedEvent) - Event instance which contains data about the current
  recording type in the call when the call recording is started.

### Returns

- `N/A`
