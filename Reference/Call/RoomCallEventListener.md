- [`void onRoomJoined(RoomJoinedEvent roomJoinedEvent)`](#on-room-joined)
- [`void onRoomLeft(RoomLeftEvent roomLeftEvent)`](#on-room-left)
- [`void onError(ErrorEvent errorEvent)`](#on-error)
- [`void onCameraVideoAdded(CameraVideoAddedEvent cameraVideoAddedEvent)`](#on-camera-video-added)
- [`void onCameraVideoUpdated(CameraVideoUpdatedEvent cameraVideoUpdatedEvent)`](#on-camera-video-updated)
- [`void onCameraVideoRemoved(CameraVideoRemovedEvent cameraVideoRemovedEvent)`](#on-camera-video-removed)
- [`void onScreenShareAdded(ScreenShareAddedEvent screenShareAddedEvent)`](#on-screen-share-added)
- [`void onScreenShareRemoved(ScreenShareRemovedEvent screenShareRemovedEvent)`](#on-screen-share-removed)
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
- [`void onParticipantBlinded(ParticipantBlindedEvent participantBlindedEvent)`](#on-participant-blinded)
- [`void onParticipantUnblinded(ParticipantUnblindedEvent participantUnblindedEvent)`](#on-participant-unblinded)
- [`void onParticipantStartedTalking(ParticipantStartedTalkingEvent participantStartedTalkingEvent)`](#on-participant-started-talking)
- [`void onParticipantStoppedTalking(ParticipantStoppedTalkingEvent participantStoppedTalkingEvent)`](#on-participant-stopped-talking)
- [`void onReconnecting(ReconnectingEvent reconnectingEvent)`](#on-room-reconnecting)
- [`void onReconnected(ReconnectedEvent reconnectedEvent)`](#on-room-reconnected)
- [`void onParticipantDisconnected(ParticipantDisconnectedEvent participantDisconnectedEvent)`](#on-participant-disconnected)
- [`void onParticipantReconnected(ParticipantReconnectedEvent participantReconnectedEvent)`](#on-participant-reconnected)
- [`void onRoomRecordingStarted(RoomRecordingStartedEvent roomRecordingStartedEvent)`](#on-room-recording-started)
- [`void onStartedTalking(StartedTalkingEvent startedTalkingEvent)`](#on-started-talking)
- [`void onStoppedTalking(StoppedTalkingEvent stoppedTalkingEvent)`](#on-stopped-talking)
- [`void onTalkingWhileMuted(TalkingWhileMutedEvent talkingWhileMutedEvent)`](#on-talking-while-muted)

\
\
<a name="on-room-joined"></a>

## `onRoomJoined(roomJoinedEvent)`

### Description

This callback method is triggered when the user joins the room.

### Arguments

- `roomJoinedEvent`: [`RoomJoinedEvent`](./RoomJoinedEvent) - Event object representing the room, including the room ID,
  name, participants, and the recording type.

### Returns

- `N/A`

\
\
<a name="on-room-left"></a>

## `onRoomLeft(roomLeftEvent)`

### Description

This callback method is triggered when the user leaves the room.

### Arguments

- `roomLeftEvent`: [`RoomLeftEvent`](./RoomLeftEvent) - Event object containing details about how the room was left,
  including any error codes.

### Returns

- `N/A`

\
\
<a name="on-error"></a>

## `onError(errorEvent)`

### Description

This callback method is triggered when a call encounters an error but does not hang up the call.

### Arguments

- `errorEvent`: [`ErrorEvent`](./ErrorEvent) - Event object containing details about the error, including error codes.

### Returns

- `N/A`

\
\
<a name="on-camera-video-added"></a>

## `onCameraVideoAdded(cameraVideoAddedEvent)`

### Description

This callback method is triggered when a local camera video stream is added to the call.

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

This callback method is triggered when the local camera video stream is updated during the call.

### Arguments

- `cameraVideoUpdatedEvent`: [`CameraVideoUpdatedEvent`](./CameraVideoUpdatedEvent) - Event object representing the
  updated local camera video RTC track.

### Returns

- `N/A`

\
\
<a name="on-camera-video-removed"></a>

## `onCameraVideoRemoved(cameraVideoRemovedEvent)`

### Description

This callback method is triggered when the local camera video stream is removed during the call.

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

This callback method is triggered when screen sharing is started locally on the call.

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

This callback method is triggered when screen sharing is stopped locally on the call.

### Arguments

- `screenShareRemovedEvent`: [`ScreenShareRemovedEvent`](./ScreenShareRemovedEvent) - Event object representing the
  reason for the removal of the screen share.

### Returns

- `N/A`

\
\
<a name="on-participant-joining"></a>

## `onParticipantJoining(participantJoiningEvent)`

### Description

This callback method is triggered when a participant attempts to join the room.

### Arguments

- `participantJoiningEvent`: [`ParticipantJoiningEvent`](./ParticipantJoiningEvent) - Event object representing the
  participant attempting to join the room, including participant details.

### Returns

- `N/A`

\
\
<a name="on-participant-joined"></a>

## `onParticipantJoined(participantJoinedEvent)`

### Description

This callback method is triggered when a participant successfully joins the room.

### Arguments

- `participantJoinedEvent`: [`ParticipantJoinedEvent`](./ParticipantJoinedEvent) - Event object representing the
  participant who joined the room, including participant details.

### Returns

- `N/A`

\
\
<a name="on-participant-left"></a>

## `onParticipantLeft(participantLeftEvent)`

### Description

This callback method is triggered when a participant leaves the room.

### Arguments

- `participantLeftEvent`: [`ParticipantLeftEvent`](./ParticipantLeftEvent) - Event object representing the
  participant who left the room, including participant details.

### Returns

- `N/A`

\
\
<a name="on-participant-camera-video-added"></a>

## `onParticipantCameraVideoAdded(participantCameraVideoAddedEvent)`

### Description

This callback method is triggered when a participant's camera video is added to the room.

### Arguments

- `participantCameraVideoAddedEvent`: [`ParticipantCameraVideoAddedEvent`](./ParticipantCameraVideoAddedEvent) - Event
  object representing the participant's camera video track.

### Returns

- `N/A`

\
\
<a name="on-participant-camera-video-removed"></a>

## `onParticipantCameraVideoRemoved(participantCameraVideoRemovedEvent)`

### Description

This callback method is triggered when a participant's camera video is removed from the room.

### Arguments

- `participantCameraVideoRemovedEvent`: [`ParticipantCameraVideoRemovedEvent`](./ParticipantCameraVideoRemovedEvent) -
  Event object representing the participant's removed camera video track.

### Returns

- `N/A`

\
\
<a name="on-participant-screen-share-added"></a>

## `onParticipantScreenShareAdded(participantScreenShareAddedEvent)`

### Description

This callback method is triggered when a participant starts sharing their screen during the room call.

### Arguments

- `participantScreenShareAddedEvent`: [`ParticipantScreenShareAddedEvent`](./ParticipantScreenShareAddedEvent) - Event
  object representing the participant's added screen share track.

### Returns

- `N/A`

\
\
<a name="on-participant-screen-share-removed"></a>

## `onParticipantScreenShareRemoved(participantScreenShareRemovedEvent)`

### Description

This callback method is triggered when a participant stops sharing their screen during the room call.

### Arguments

- `participantScreenShareRemovedEvent`: [`ParticipantScreenShareRemovedEvent`](./ParticipantScreenShareRemovedEvent) -
  Event object representing the participant's removed screen share track.

### Returns

- `N/A`

\
\
<a name="on-participant-muted"></a>

## `onParticipantMuted(participantMutedEvent)`

### Description

This callback method is triggered when a participant mutes themselves during the room call.

### Arguments

- `participantMutedEvent`: [`ParticipantMutedEvent`](./ParticipantMutedEvent) - Event object representing the
  participant who muted themselves.

### Returns

- `N/A`

\
\
<a name="on-participant-unmuted"></a>

## `onParticipantUnmuted(participantUnmutedEvent)`

### Description

This callback method is triggered when a participant mutes themselves during the room call.

### Arguments

- `participantMutedEvent`: [`ParticipantMutedEvent`](./ParticipantMutedEvent) - Event object representing the
  participant who muted themselves.

### Returns

- `N/A`

\
\
<a name="on-participant-deaf"></a>

## `onParticipantDeaf(participantDeafEvent)`

### Description

This callback method is triggered when a participant has been deafened in the room call.

### Arguments

- `participantDeafEvent`: [`ParticipantDeafEvent`](./ParticipantDeafEvent) - Event object representing the
  participant who was deafened.

### Returns

- `N/A`

\
\
<a name="on-participant-undeaf"></a>

## `onParticipantUndeaf(participantUndeafEvent)`

### Description

This callback method is triggered when a participant has been undeafened in the room call.

### Arguments

- `participantUndeafEvent`: [`ParticipantUndeafEvent`](./ParticipantUndeafEvent) - Event object representing the
  participant who was undeafened.

### Returns

- `N/A`

\
\
<a name="on-participant-blinded"></a>

## `onParticipantBlinded(participantBlindedEvent)`

### Description

This callback method is triggered when a participant has been blinded in the room call.

### Arguments

- `participantBlindedEvent`: [`ParticipantBlindedEvent`](./ParticipantBlindedEvent) - Event object representing the
  participant who was blinded.

### Returns

- `N/A`

\
\
<a name="on-participant-unblinded"></a>

## `onParticipantUnblinded(participantUnblindedEvent)`

### Description

This callback method is triggered when a participant has been unblinded in the room call.

### Arguments

- `participantUnblindedEvent`: [`ParticipantUnblindedEvent`](./ParticipantUnblindedEvent) - Event object representing the
  participant who was unblinded.

### Returns

- `N/A`

\
\
<a name="on-participant-started-talking"></a>

## `onParticipantStartedTalking(participantStartedTalkingEvent)`

### Description

This callback method is triggered when a participant starts talking during the room call.

### Arguments

- `participantStartedTalkingEvent`: [`ParticipantStartedTalkingEvent`](./ParticipantStartedTalkingEvent) - Event object
  representing the participant who started talking.

### Returns

- `N/A`

\
\
<a name="on-participant-stopped-talking"></a>

## `onParticipantStoppedTalking(participantStoppedTalkingEvent)`

### Description

This callback method is triggered when a participant stops talking during the room call.

### Arguments

- `participantStoppedTalkingEvent`: [`ParticipantStoppedTalkingEvent`](./ParticipantStoppedTalkingEvent) - Event object
  representing the participant who stopped talking.

### Returns

- `N/A`

\
\
<a name="on-room-reconnecting"></a>

## `onReconnecting(reconnectingEvent)`

### Description

This callback method is triggered when the room call initiates the reconnecting process.

### Arguments

- `reconnectingEvent`: [`ReconnectingEvent`](./ReconnectingEvent) - Event object representing the initiation of the room
  call reconnecting process, with no additional data.

### Returns

- `N/A`

\
\
<a name="on-room-reconnected"></a>

## `onReconnected(reconnectedEvent)`

### Description

This callback method is triggered when the room call has been successfully reconnected.

### Arguments

- `reconnectedEvent`: [`ReconnectedEvent`](./ReconnectedEvent) - Event object representing the successful
  reconnecting of the room call.

### Returns

- `N/A`

\
\
<a name="on-participant-disconnected"></a>

## `onParticipantDisconnected(participantDisconnectedEvent)`

### Description

This callback method is triggered when a participant disconnects from the room.

### Arguments

- `participantDisconnectedEvent`: [`ParticipantDisconnectedEvent`](./ParticipantDisconnectedEvent) - Event object
  representing the participant who has disconnected from the room.

### Returns

- `N/A`

\
\
<a name="on-participant-reconnected"></a>

## `onParticipantReconnected(participantReconnectedEvent)`

### Description

This callback method is triggered when a participant reconnects to the room.

### Arguments

- `participantReconnectedEvent`: [`ParticipantReconnectedEvent`](./ParticipantReconnectedEvent) - Event object
  representing the participant who has reconnected to the room.

### Returns

- `N/A`

\
\
<a name="on-room-recording-started"></a>

## `onRoomRecordingStarted(roomRecordingStartedEvent)`

### Description

This callback method is triggered when the room call recording starts.

### Arguments

- `roomRecordingStartedEvent`: [`RoomRecordingStartedEvent`](./RoomRecordingStartedEvent) - Event object containing
  details about the recording type when room call recording is started.

### Returns

- `N/A`

\
\
<a name="on-started-talking"></a>

## `onStartedTalking(startedTalkingEvent)`

### Description

This callback method is triggered when the local participant starts talking.

### Arguments

- `startedTalkingEvent`: [`StartedTalkingEvent`](./StartedTalkingEvent) - Event object representing the start of local participant's speech.
  This event does not include any additional data.

### Returns

- `N/A`

\
\
<a name="on-stopped-talking"></a>

## `onStoppedTalking(stoppedTalkingEvent)`

### Description

This callback method is triggered when the local participant stops talking.

### Arguments

- `stoppedTalkingEvent`: [`StoppedTalkingEvent`](./StoppedTalkingEvent) - Event object representing the end of local participant's speech.
  This event does not include any additional data.

### Returns

- `N/A`

\
\
<a name="on-talking-while-muted"></a>

## `onTalkingWhileMuted(talkingWhileMutedEvent)`

### Description

This callback method is triggered when the local participant is talking while muted and the `detectTalkingWhileMuted` option is enabled in [`AudioOptions`](./AudioOptions).

### Arguments

- `talkingWhileMutedEvent`: [`TalkingWhileMutedEvent`](./TalkingWhileMutedEvent) - Event object representing the detection of talking while muted.
  This event does not include any additional data.

### Returns

- `N/A`