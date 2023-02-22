- [`void onRoomJoined(RoomJoinedEvent roomJoinedEvent)`](#on-room-joined)
- [`void onRoomLeft(RoomLeftEvent roomLeftEvent)`](#on-room-left)
- [`void onError(ErrorEvent errorEvent)`](#on-error)
- [`void onCameraVideoAdded(CameraVideoAddedEvent cameraVideoAddedEvent)`](#on-camera-video-added)
- [`void onCameraVideoUpdated(CameraVideoUpdatedEvent cameraVideoUpdatedEvent)`](#on-camera-video-updated)
- [`void onCameraVideoRemoved()`](#on-camera-video-removed)
- [`void onScreenShareAdded(ScreenShareAddedEvent screenShareAddedEvent)`](#on-screen-share-added)
- [`void onScreenShareRemoved()`](#on-screen-share-removed)
- [`void onParticipantJoining(ParticipantJoiningEvent participantJoiningEvent)`](#on-participant-joining)
- [`void onParticipantJoined(ParticipantJoinedEvent participantJoinedEvent)`](#on-participant-joined)
- [`void onParticipantLeft(ParticipantLeftEvent participantLeftEvent)`](#on-participant-left)
- [`void onParticipantCameraVideoAdded(ParticipantCameraVideoAddedEvent participantCameraVideoAddedEvent)`](#on-participant-camera-video-added)
- [`void onParticipantCameraVideoRemoved(ParticipantCameraVideoRemovedEvent participantCameraVideoRemovedEvent)`](#on-participant-camera-video-removed)
- [`void onParticipantScreenShareAdded(ParticipantScreenShareAddedEvent participantScreenShareAddedEvent)`](#on-participant-screen-share-added)
- [`void onParticipantScreenShareRemoved(ParticipantScreenShareRemovedEvent participantScreenShareRemovedEvent)`](#on-participant-screen-share-removed)
- [`void onParticipantMuted(ParticipantMutedEvent participantMutedEvent)`](#on-participant-muted)
- [`void onParticipantUnmuted(ParticipantUnmutedEvent participantUnmutedEvent)`](#on-participant-unmuted)
- [`void onParticipantDeaf(ParticipantDeafEvent participantDeafEvent)`](#on-participant-deaf)
- [`void onParticipantUndeaf(ParticipantUndeafEvent participantUndeafEvent)`](#on-participant-undeaf)
- [`void onParticipantStartedTalking(ParticipantStartedTalkingEvent participantStartedTalkingEvent)`](#on-participant-started-talking)
- [`void onParticipantStoppedTalking(ParticipantStoppedTalkingEvent participantStoppedTalkingEvent)`](#on-participant-stopped-talking)

\
\
<a name="on-room-joined"></a>

## `onRoomJoined(roomJoinedEvent)`

### Description

Method that is triggered when the user has joined the room

### Arguments

- `roomJoinedEvent`: [`RoomJoinedEvent`](./RoomJoinedEvent) - Event instance which contains data about the room that has been joined. Contains data about the room id, name, and the participants already inside the room.

### Returns

- `N/A`

\
\
<a name="on-room-left"></a>

## `onRoomLeft(roomLeftEvent)`

### Description

Method that is triggered when the user has left a room

### Arguments

- `roomLeftEvent`: [`RoomLeftEvent`](./RoomLeftEvent) - Event instance which contains data about the manner in which the room has been left. Contains data about the error code that the room has been left with, be it no error or other.

### Returns

- `N/A`

\
\
<a name="on-error"></a>

## `onError(errorEvent)`

### Description

Method that is triggered when a call has encountered an error which does not hang up the call.

### Arguments

- `errorEvent`: [`ErrorEvent`](./ErrorEvent) - Event instance which contains data relevant to the error.
   Contains data about the error code.

### Returns

- `N/A`

\
\
<a name="on-camera-video-added"></a>

## `void onCameraVideoAdded(CameraVideoAddedEvent cameraVideoAddedEvent)`

### Description

Method that is triggered when camera video has been added locally on a call.

### Arguments

- `cameraVideoAddedEvent`: [`CameraVideoAddedEvent`](./CameraVideoAddedEvent) - Event instance which contains the local camera RTC video track.

### Returns

- `N/A`

\
\
<a name="on-camera-video-updated"></a>

## `void onCameraVideoUpdated(CameraVideoUpdatedEvent cameraVideoUpdatedEvent)`

### Description

Method that is triggered when camera video has been updated (in any way changed) locally on a call.

### Arguments

- `cameraVideoUpdatedEvent`: [`CameraVideoUpdatedEvent`](./CameraVideoUpdatedEvent) - Event instance which contains the updated local camera
  RTC video track.

### Returns

- `N/A`

\
\
<a name="on-camera-video-removed"></a>

## `void onCameraVideoRemoved()`

### Description

Method that is triggered when camera video has been removed locally on a call.

### Arguments

- `none`

### Returns

- `N/A`

\
\
<a name="on-screen-share-added"></a>

## `void onScreenShareAdded(ScreenShareAddedEvent screenShareAddedEvent)`

### Description

Method that is triggered when screen sharing has been started locally on a call.

### Arguments

- `screenShareAddedEvent`: [`ScreenShareAddedEvent`](.ScreenShareAddedEvent) - Event instance which contains the local screenshare
  RTC video track.

### Returns

- `N/A`

\
\
<a name="on-screen-share-removed"></a>

## `void onScreenShareRemoved()`

### Description

Method that is triggered when screen sharing has been stopped locally on a call.

### Arguments

- `none`

### Returns

- `N/A`

\
\
<a name="on-participant-joining"></a>

## `void onParticipantJoining(ParticipantJoiningEvent participantJoiningEvent)`

### Description

Method that is triggered when another participant is being added to the room.

### Arguments

- `participantJoiningEvent`: [`ParticipantJoiningEvent`](./ParticipantJoiningEvent) - Event instance which contains data about the participant that is currently trying to join the room.

### Returns

- `N/A`

\
\
<a name="on-participant-joined"></a>

## `void onParticipantJoined(ParticipantJoinedEvent participantJoinedEvent)`

### Description

Method that is triggered when another participant has been added to the room.

### Arguments

- `participantJoinedEvent`: [`ParticipantJoinedEvent`](./ParticipantJoinedEvent) - Event instance which contains data about the participant that has joined the room.

### Returns

- `N/A`

\
\
<a name="on-participant-left"></a>

## `void onParticipantLeft(ParticipantLeftEvent participantLeftEvent)`

### Description

Method that is triggered when another participant has left the room.

### Arguments

- `participantLeftEvent`: [`ParticipantLeftEvent`](./ParticipantLeftEvent) - Event instance which contains data about the participant that has left the room.

### Returns

- `N/A`

\
\
<a name="on-participant-camera-video-added"></a>

## `void onParticipantCameraVideoAdded(ParticipantCameraVideoAddedEvent participantCameraVideoAddedEvent)`

### Description

Method that is triggered when another participant has added their camera video to the room.

### Arguments

- `participantCameraVideoAddedEvent`: [`ParticipantCameraVideoAddedEvent`](./ParticipantCameraVideoAddedEvent) -
   Event instance which contains data about the added remote camera video and which specific participant added it.

### Returns

- `N/A`

\
\
<a name="on-participant-camera-video-removed"></a>

## `void onParticipantCameraVideoRemoved(ParticipantCameraVideoRemovedEvent participantCameraVideoRemovedEvent)`

### Description

Method that is triggered when another participant has removed their camera video from the room.

### Arguments

- `participantCameraVideoRemovedEvent`: [`ParticipantCameraVideoRemovedEvent`](./ParticipantCameraVideoRemovedEvent) -
   Event instance which contains data describing which participant removed their camera video.

### Returns

- `N/A`

\
\
<a name="on-participant-screen-share-added"></a>

## `void onParticipantScreenShareAdded(ParticipantScreenShareAddedEvent participantScreenShareAddedEvent)`

### Description

Method that is triggered when another participant has shared their screen to the room.

### Arguments

- `participantScreenShareAddedEvent`: [`ParticipantScreenShareAddedEvent`](./ParticipantScreenShareAddedEvent) -
   Event instance which contains data about the added remote screenshare video and which specific participant added it.

### Returns

- `N/A`
\
\
  <a name="on-participant-screen-share-removed"></a>

## `void onParticipantScreenShareRemoved(ParticipantScreenShareRemovedEvent participantScreenShareRemovedEvent)`

### Description

Method that is triggered when another participant has removed their shared screen from the room.

### Arguments

- `participantScreenShareRemovedEvent`: [`ParticipantScreenShareRemovedEvent`](./ParticipantScreenShareRemovedEvent) -
   Event instance which contains data describing which participant removed their screenshare video.

### Returns

- `N/A`

\
\
<a name="on-participant-muted"></a>

## `void onParticipantMuted(ParticipantMutedEvent participantMutedEvent)`

### Description

Method that is triggered when another participant has been muted in the room.

### Arguments

- `participantMutedEvent`: [`ParticipantMutedEvent`](./ParticipantMutedEvent) - Event instance which contains data describing which participant has been muted.

### Returns

- `N/A`

\
\
<a name="on-participant-unmuted"></a>

## `void onParticipantUnmuted(ParticipantUnmutedEvent participantUnmutedEvent)`

### Description

Method that is triggered when another participant has been unmuted in the room.

### Arguments

- `participantUnmutedEvent`: [`ParticipantUnmutedEvent`](./ParticipantUnmutedEvent) - Event instance which contains data describing which participant has been unmuted.

### Returns

- `N/A`

\
\
<a name="on-participant-deaf"></a>

## `void onParticipantDeaf(ParticipantDeafEvent participantDeafEvent)`

### Description

Method that is triggered when another participant has been deafened in the room.

### Arguments

- `participantDeafEvent`: [`ParticipantDeafEvent`](./ParticipantDeafEvent) - Event instance which contains data describing which participant has been deafened.

### Returns

- `N/A`

\
\
<a name="on-participant-undeaf"></a>

## `void onParticipantUndeaf(ParticipantUndeafEvent participantUndeafEvent)`

### Description

Method that is triggered when another participant has been undeafened in the room.

### Arguments

- `participantUndeafEvent`: [`ParticipantUndeafEvent`](./ParticipantUndeafEvent) - Event instance which contains data describing which participant has been undeafened.

### Returns

- `N/A`

\
\
<a name="on-participant-started-talking"></a>

## `void onParticipantStartedTalking(ParticipantStartedTalkingEvent participantStartedTalkingEvent)`

### Description

Method that is triggered when another participant starts talking in the room.

### Arguments

- `participantStartedTalkingEvent`: [`ParticipantStartedTalkingEvent`](./ParticipantStartedTalkingEvent) - Event instance which contains data which participant has started talking.

### Returns

- `N/A`

\
\
<a name="on-participant-stopped-talking"></a>

## `void onParticipantStoppedTalking(ParticipantStoppedTalkingEvent participantStoppedTalkingEvent)`

### Description

Method that is triggered when another participant stops talking in the room.

### Arguments

- `participantStoppedTalkingEvent`: [`ParticipantStoppedTalkingEvent`](./ParticipantStoppedTalkingEvent) - Event instance which contains data which participant has stopped talking.

### Returns

- `N/A`
