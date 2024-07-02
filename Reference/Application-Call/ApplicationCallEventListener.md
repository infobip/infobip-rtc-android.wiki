- [`void onRinging(CallRingingEvent callRingingEvent)`](#on-ringing)
- [`void onEarlyMedia(CallEarlyMediaEvent callEarlyMediaEvent)`](#on-early-media)
- [`void onEstablished(CallEstablishedEvent callEstablishedEvent)`](#on-established)
- [`void onHangup(CallHangupEvent callHangupEvent)`](#on-hangup)
- [`void onError(ErrorEvent errorEvent)`](#on-error)
- [`void onCameraVideoAdded(CameraVideoAddedEvent cameraVideoAddedEvent)`](#on-camera-video-added)
- [`void onCameraVideoUpdated(CameraVideoUpdatedEvent cameraVideoUpdatedEvent)`](#on-camera-video-updated)
- [`void onCameraVideoRemoved()`](#on-camera-video-removed)
- [`void onScreenShareAdded(ScreenShareAddedEvent screenShareAddedEvent)`](#on-screen-share-added)
- [`void onScreenShareRemoved(ScreenShareRemovedEvent screenShareRemovedEvent)`](#on-screen-share-removed)
- [`void onConferenceJoined(ConferenceJoinedEvent conferenceJoinedEvent)`](#on-conference-joined)
- [`void onConferenceLeft(ConferenceLeftEvent conferenceLeftEvent)`](#on-conference-left)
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
- [`void onDialogJoined(DialogJoinedEvent dialogJoinedEvent)`](#on-dialog-joined)
- [`void onDialogLeft(DialogLeftEvent dialogLeftEvent)`](#on-dialog-left)
- [`void onReconnecting(ReconnectingEvent reconnectingEvent)`](#on-reconnecting)
- [`void onReconnected(ReconnectedEvent reconnectedEvent)`](#on-reconnected)
- [`void onCallRecordingStarted(CallRecordingStartedEvent callRecordingStartedEvent)`](#on-call-recording-started)
- [`void onCallRecordingStopped(CallRecordingStoppedEvent callRecordingStoppedEvent)`](#on-call-recording-stopped)
- [`void onConferneceRecordingStarted(ConferenceRecordingStartedEvent conferenceRecordingStartedEvent)`](#on-conference-recording-started)
- [`void onConferenceRecordingStopped(ConferenceRecordingStoppedEvent conferenceRecordingStoppedEvent)`](#on-conference-recording-stopped)
- [`void onDialogRecordingStarted(DialogRecordingStartedEvent dialogRecordingStartedEvent)`](#on-dialog-recording-started)
- [`void onDialogRecordingStopped(DialogRecordingStoppedEvent dialogRecordingStoppedEvent)`](#on-dialog-recording-stopped)

\
\
<a name="on-ringing"></a>

## `onRinging(callRingingEvent)`

### Description

Method that is triggered when a call is ringing

### Arguments

- `callRingingEvent`: [`CallRingingEvent`](./CallRingingEvent) - Event instance which is used when a call is ringing.
  Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-early-media"></a>

## `onEarlyMedia(callEarlyMediaEvent)`

### Description

Method that is triggered when there is media to be played before establishing a call.

### Arguments

- `callEarlyMediaEvent`: [`CallEarlyMediaEvent`](./CallEarlyMediaEvent) - Event instance which is used when there is
  media to be played before establishing a call. Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-established"></a>

## `onEstablished(callEstablishedEvent)`

### Description

Method that is triggered when a call is established.

### Arguments

- `callEstablishedEvent`: [`CallEstablishedEvent`](./CallEstablishedEvent) - Event instance relevant for establishing a
  call. Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-hangup"></a>

## `onHangup(callHangupEvent)`

### Description

Method that is triggered when a call has been hung up. This covers both normal hang up and when a call has been hung up
because of an error.

### Arguments

- `callHangupEvent`: [`CallHangupEvent`](./CallHangupEvent) - Event instance which contains data relevant to the hangup.
  Contains data about the hangup error code, which informs if the call ended without an error or with a certain error (
  depending on the code).

### Returns

- `N/A`

\
\
<a name="on-error"></a>

## `onError(errorEvent)`

### Description

Method that is triggered when a call has encountered an error which does not hang up the call.

### Arguments

- `errorEvent`: [`ErrorEvent`](./ErrorEvent) - Event instance which contains data relevant to the error. Contains data
  about the error code.

### Returns

- `N/A`

\
\
<a name="on-camera-video-added"></a>

## `onCameraVideoAdded(cameraVideoAddedEvent)`

### Description

Method that is triggered when camera video has been added locally on a call.

### Arguments

- `cameraVideoAddedEvent`: [`CameraVideoAddedEvent`](./CameraVideoAddedEvent) - Event instance which contains the local
  camera RTC video track.

### Returns

- `N/A`

\
\
<a name="on-camera-video-updated"></a>

## `onCameraVideoUpdated(cameraVideoUpdatedEvent)`

### Description

Method that is triggered when camera video has been updated (in any way changed) locally on a call.

### Arguments

- `cameraVideoUpdatedEvent`: [`CameraVideoUpdatedEvent`](./CameraVideoUpdatedEvent) - Event instance which contains the
  updated local camera RTC video track.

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

- `screenShareAddedEvent`: [`ScreenShareAddedEvent`](./ScreenShareAddedEvent) - Event instance which contains the local
  screenshare RTC video track.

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
<a name="on-conference-joined"></a>

## `onConferenceJoined(conferenceJoinedEvent)`

### Description

Method that is triggered when the call has been added into a conference.

### Arguments

- `conferenceJoinedEvent`: [`ConferenceJoinedEvent`](./ConferenceJoinedEvent) - Event instance which contains data about
  the conference that has been joined. Contains data about the conference id, name, and the participants already inside
  the conference.

### Returns

- `N/A`

\
\
<a name="on-conference-left"></a>

## `onConferenceLeft(conferenceLeftEvent)`

### Description

Method that is triggered when the call has been removed from a conference.

### Arguments

- `conferenceLeftEvent`: [`ConferenceLeftEvent`](./ConferenceLeftEvent) - Event instance which contains data about the
  manner in which the conference has been left. Contains data about the error code that the conference has been left
  with, be it no error or other.

### Returns

- `N/A`

\
\
<a name="on-participant-joining"></a>

## `onParticipantJoining(participantJoiningEvent)`

### Description

Method that is triggered when another participant is being added to the conference.

### Arguments

- `participantJoiningEvent`: [`ParticipantJoiningEvent`](./ParticipantJoiningEvent) - Event instance which contains data
  about the participant that is currently trying to join the conference.

### Returns

- `N/A`

\
\
<a name="on-participant-joined"></a>

## `onParticipantJoined(participantJoinedEvent)`

### Description

Method that is triggered when another participant has been added to the conference.

### Arguments

- `participantJoinedEvent`: [`ParticipantJoinedEvent`](./ParticipantJoinedEvent) - Event instance which contains data
  about the participant that has joined the conference.

### Returns

- `N/A`

\
\
<a name="on-participant-left"></a>

## `onParticipantLeft(participantLeftEvent)`

### Description

Method that is triggered when another participant has left the conference.

### Arguments

- `participantLeftEvent`: [`ParticipantLeftEvent`](./ParticipantLeftEvent) - Event instance which contains data about
  the participant that has left the conference.

### Returns

- `N/A`

\
\
<a name="on-participant-camera-video-added"></a>

## `onParticipantCameraVideoAdded(participantCameraVideoAddedEvent)`

### Description

Method that is triggered when another participant has added their camera video to the conference.

### Arguments

- `participantCameraVideoAddedEvent`: [`ParticipantCameraVideoAddedEvent`](./ParticipantCameraVideoAddedEvent) - Event
  instance which contains data about the added remote camera video and which specific participant added it.

### Returns

- `N/A`

\
\
<a name="on-participant-camera-video-removed"></a>

## `onParticipantCameraVideoRemoved(participantCameraVideoRemovedEvent)`

### Description

Method that is triggered when another participant has removed their camera video from the conference.

### Arguments

- `participantCameraVideoRemovedEvent`: [`ParticipantCameraVideoRemovedEvent`](./ParticipantCameraVideoRemovedEvent) -
  Event instance which contains data describing which participant removed their camera video.

### Returns

- `N/A`

\
\
<a name="on-participant-screen-share-added"></a>

## `onParticipantScreenShareAdded(participantScreenShareAddedEvent)`

### Description

Method that is triggered when another participant has shared their screen to the conference.

### Arguments

- `participantScreenShareAddedEvent`: [`ParticipantScreenShareAddedEvent`](./ParticipantScreenShareAddedEvent) - Event
  instance which contains data about the added remote screenshare video and which specific participant added it.

### Returns

- `N/A`

\
\
<a name="on-participant-screen-share-removed"></a>

## `onParticipantScreenShareRemoved(participantScreenShareRemovedEvent)`

### Description

Method that is triggered when another participant has removed their shared screen from the conference.

### Arguments

- `participantScreenShareRemovedEvent`: [`ParticipantScreenShareRemovedEvent`](./ParticipantScreenShareRemovedEvent) -
  Event instance which contains data describing which participant removed their screenshare video.

### Returns

- `N/A`

\
\
<a name="on-participant-muted"></a>

## `onParticipantMuted(participantMutedEvent)`

### Description

Method that is triggered when another participant has been muted in the conference.

### Arguments

- `participantMutedEvent`: [`ParticipantMutedEvent`](./ParticipantMutedEvent) - Event instance which contains data
  describing which participant has been muted.

### Returns

- `N/A`

\
\
<a name="on-participant-unmuted"></a>

## `onParticipantUnmuted(participantUnmutedEvent)`

### Description

Method that is triggered when another participant has been unmuted in the conference.

### Arguments

- `participantUnmutedEvent`: [`ParticipantUnmutedEvent`](./ParticipantUnmutedEvent) - Event instance which contains data
  describing which participant has been unmuted.

### Returns

- `N/A`

\
\
<a name="on-participant-deaf"></a>

## `onParticipantDeaf(participantDeafEvent)`

### Description

Method that is triggered when another participant has been deafened in the conference.

### Arguments

- `participantDeafEvent`: [`ParticipantDeafEvent`](./ParticipantDeafEvent) - Event instance which contains data
  describing which participant has been deafened.

### Returns

- `N/A`

\
\
<a name="on-participant-undeaf"></a>

## `onParticipantUndeaf(participantUndeafEvent)`

### Description

Method that is triggered when another participant has been undeafened in the conference.

### Arguments

- `participantUndeafEvent`: [`ParticipantUndeafEvent`](./ParticipantUndeafEvent) - Event instance which contains data
  describing which participant has been undeafened.

### Returns

- `N/A`

\
\
<a name="on-participant-started-talking"></a>

## `onParticipantStartedTalking(participantStartedTalkingEvent)`

### Description

Method that is triggered when another participant starts talking in the conference.

### Arguments

- `participantStartedTalkingEvent`: [`ParticipantStartedTalkingEvent`](./ParticipantStartedTalkingEvent) - Event
  instance which contains data which participant has started talking.

### Returns

- `N/A`

\
\
<a name="on-participant-stopped-talking"></a>

## `onParticipantStoppedTalking(participantStoppedTalkingEvent)`

### Description

Method that is triggered when another participant stops talking in the conference.

### Arguments

- `participantStoppedTalkingEvent`: [`ParticipantStoppedTalkingEvent`](./ParticipantStoppedTalkingEvent) - Event
  instance which contains data which participant has stopped talking.

### Returns

- `N/A`

\
\
<a name="on-dialog-joined"></a>

## `onDialogJoined(dialogJoinedEvent)`

### Description

Method that is triggered when the call joins a dialog.

### Arguments

- `dialogJoinedEvent`: [`DialogJoinedEvent`](./DialogJoinedEvent) - Event instance which contains data about the joined
  dialog, including the dialog id and the remote participant.

### Returns

- `N/A`

\
\
<a name="on-dialog-left"></a>

## `onDialogLeft(dialogLeftEvent)`

### Description

Method that is triggered when the call leaves the dialog.

### Arguments

- `dialogLeftEvent`: [`DialogLeftEvent`](./DialogLeftEvent) - Event instance which contains data about the manner in
  which the dialog has been left, including the error code that the dialog has been left with, be it no error or other.

### Returns

- `N/A`

\
\
<a name="on-reconnecting"></a>

## `onReconnecting(reconnectingEvent)`

### Description

Method that is triggered when the call initiates reconnecting process.

### Arguments

- `reconnectingEvent`: [`ReconnectingEvent`](./ReconnectingEvent) - Event instance which is used when the call initiates
  the reconnecting process. Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-reconnected"></a>

## `onReconnected(reconnectedEvent)`

### Description

Method that is triggered when the call has been successfully reconnected.

### Arguments

- `reconnectedEvent`: [`ReconnectedEvent`](./ReconnectedEvent) - Event instance which is used when the call has been
  reconnected. Does not contain any additional data.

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

\
\
<a name="on-call-recording-stopped"></a>

## `onCallRecordingStopped(callRecordingStoppedEvent)`

### Description

Method that is triggered when the call recording has been stopped.

### Arguments

- `callRecordingStoppedEvent`: [`CallRecordingStoppedEvent`](./CallRecordingStoppedEvent) - Event instance which is used when a call
  recording has been stopped. Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-conference-recording-started"></a>

## `onConferenceRecordingStarted(conferenceRecordingStartedEvent)`

### Description

Method that is triggered when the conference recording has been started.

### Arguments

- `conferenceRecordingStartedEvent`: [`ConferenceRecordingStartedEvent`](./ConferenceRecordingStartedEvent) - Event instance which contains data about the current
  recording type in the conference when the conference recording is started.

### Returns

- `N/A`

\
\
<a name="on-conference-recording-stopped"></a>

## `onConferenceRecordingStopped(conferenceRecordingStoppedEvent)`

### Description

Method that is triggered when the conference recording has been stopped.

### Arguments

- `conferenceRecordingStoppedEvent`: [`ConferenceRecordingStoppedEvent`](./ConferenceRecordingStoppedEvent) - Event instance which is used when a conference
  recording has been stopped. Does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-dialog-recording-started"></a>

## `onDialogRecordingStarted(dialogRecordingStartedEvent)`

### Description

Method that is triggered when the dialog recording has been started.

### Arguments

- `dialogRecordingStartedEvent`: [`DialogRecordingStartedEvent`](./DialogRecordingStartedEvent) - Event instance which contains data about the current
  recording type in the dialog when the dialog recording is started.

### Returns

- `N/A`

\
\
<a name="on-dialog-recording-stopped"></a>

## `onDialogRecordingStopped(dialogRecordingStoppedEvent)`

### Description

Method that is triggered when the dialog recording has been stopped.

### Arguments

- `dialogRecordingStoppedEvent`: [`DialogRecordingStoppedEvent`](./DialogRecordingStoppedEvent) - Event instance which is used when a dialog
  recording has been stopped. Does not contain any additional data.

### Returns

- `N/A`
