- [`void onRinging(CallRingingEvent callRingingEvent)`](#on-ringing)
- [`void onEarlyMedia(CallEarlyMediaEvent callEarlyMediaEvent)`](#on-early-media)
- [`void onEstablished(CallEstablishedEvent callEstablishedEvent)`](#on-established)
- [`void onHangup(CallHangupEvent callHangupEvent)`](#on-hangup)
- [`void onError(ErrorEvent errorEvent)`](#on-error)
- [`void onCameraVideoAdded(CameraVideoAddedEvent cameraVideoAddedEvent)`](#on-camera-video-added)
- [`void onCameraVideoUpdated(CameraVideoUpdatedEvent cameraVideoUpdatedEvent)`](#on-camera-video-updated)
- [`void onCameraVideoRemoved(CameraVideoRemovedEvent cameraVideoRemovedEvent)`](#on-camera-video-removed)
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
- [`void onParticipantBlinded(ParticipantBlindedEvent participantBlindedEvent)`](#on-participant-blinded)
- [`void onParticipantUnblinded(ParticipantUnblindedEvent participantUnblindedEvent)`](#on-participant-unblinded)
- [`void onParticipantStartedTalking(ParticipantStartedTalkingEvent participantStartedTalkingEvent)`](#on-participant-started-talking)
- [`void onParticipantStoppedTalking(ParticipantStoppedTalkingEvent participantStoppedTalkingEvent)`](#on-participant-stopped-talking)
- [`void onDialogJoined(DialogJoinedEvent dialogJoinedEvent)`](#on-dialog-joined)
- [`void onDialogLeft(DialogLeftEvent dialogLeftEvent)`](#on-dialog-left)
- [`void onReconnecting(ReconnectingEvent reconnectingEvent)`](#on-reconnecting)
- [`void onReconnected(ReconnectedEvent reconnectedEvent)`](#on-reconnected)
- [`void onParticipantDisconnected(ParticipantDisconnectedEvent participantDisconnectedEvent)`](#on-participant-disconnected)
- [`void onParticipantReconnected(ParticipantReconnectedEvent participantReconnectedEvent)`](#on-participant-reconnected)
- [`void onCallRecordingStarted(CallRecordingStartedEvent callRecordingStartedEvent)`](#on-call-recording-started)
- [`void onCallRecordingStopped(CallRecordingStoppedEvent callRecordingStoppedEvent)`](#on-call-recording-stopped)
- [`void onConferenceRecordingStarted(ConferenceRecordingStartedEvent conferenceRecordingStartedEvent)`](#on-conference-recording-started)
- [`void onConferenceRecordingStopped(ConferenceRecordingStoppedEvent conferenceRecordingStoppedEvent)`](#on-conference-recording-stopped)
- [`void onDialogRecordingStarted(DialogRecordingStartedEvent dialogRecordingStartedEvent)`](#on-dialog-recording-started)
- [`void onDialogRecordingStopped(DialogRecordingStoppedEvent dialogRecordingStoppedEvent)`](#on-dialog-recording-stopped)
- [`void onRoleChanged(RoleChangedEvent roleChangedEvent)`](#on-role-changed)
- [`void onParticipantRoleChanged(ParticipantRoleChangedEvent participantRoleChangedEvent)`](#on-participant-role-changed)
- [`void onStartedTalking(StartedTalkingEvent startedTalkingEvent)`](#on-started-talking)
- [`void onStoppedTalking(StoppedTalkingEvent stoppedTalkingEvent)`](#on-stopped-talking)
- [`void onTalkingWhileMuted(TalkingWhileMutedEvent talkingWhileMutedEvent)`](#on-talking-while-muted)
- [`void onMessageReceived(MessageReceivedEvent messageReceivedEvent)`](#on-message-received)
- [`void onMachineDetectionFinished(MachineDetectionFinishedEvent machineDetectionFinishedEvent)`](#on-machine-detection-finished)
- [`void onMachineDetectionFailed(MachineDetectionFailedEvent machineDetectionFailedEvent)`](#on-machine-detection-failed)

\
\
<a name="on-ringing"></a>

## `onRinging(callRingingEvent)`

### Description

This callback method is triggered when the call transitions to the ringing state.

### Arguments

- `callRingingEvent`: [`CallRingingEvent`](./CallRingingEvent) - Event object representing the ringing state. This event
  does not include any additional data.

### Returns

- `N/A`

\
\
<a name="on-early-media"></a>

## `onEarlyMedia(callEarlyMediaEvent)`

### Description

This callback method is triggered when early media playback becomes available prior to the call being established.

### Arguments

- `callEarlyMediaEvent`: [`CallEarlyMediaEvent`](./CallEarlyMediaEvent) - Event object representing early media
  playback. This event does not include any additional data.

### Returns

- `N/A`

\
\
<a name="on-established"></a>

## `onEstablished(callEstablishedEvent)`

### Description

This callback method is triggered when the call is successfully connected.

### Arguments

- `callEstablishedEvent`: [`CallEstablishedEvent`](./CallEstablishedEvent) - Event object representing the established
  call state. This event does not include any additional data.

### Returns

- `N/A`

\
\
<a name="on-hangup"></a>

## `onHangup(callHangupEvent)`

### Description

This callback method is triggered when the call terminates, either successfully or due to an error.

### Arguments

- `callHangupEvent`: [`CallHangupEvent`](./CallHangupEvent) - Event object containing details about the call
  termination, including error codes.

### Returns

- `N/A`

\
\
<a name="on-error"></a>

## `onError(errorEvent)`

### Description

This callback method is triggered when a non-terminating error occurs during the call.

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
<a name="on-conference-joined"></a>

## `onConferenceJoined(conferenceJoinedEvent)`

### Description

This callback method is triggered when the call is added to the conference.

### Arguments

- `conferenceJoinedEvent`: [`ConferenceJoinedEvent`](./ConferenceJoinedEvent) - Event object representing the
  conference, including the conference ID, name, participants, and the recording type.

### Returns

- `N/A`

\
\
<a name="on-conference-left"></a>

## `onConferenceLeft(conferenceLeftEvent)`

### Description

This callback method is triggered when the call is removed from the conference.

### Arguments

- `conferenceLeftEvent`: [`ConferenceLeftEvent`](./ConferenceLeftEvent) - Event object containing details about how
  the conference was left, including any error codes.

### Returns

- `N/A`

\
\
<a name="on-participant-joining"></a>

## `onParticipantJoining(participantJoiningEvent)`

### Description

This callback method is triggered when a participant attempts to join the conference.

### Arguments

- `participantJoiningEvent`: [`ParticipantJoiningEvent`](./ParticipantJoiningEvent) - Event object representing the
  participant attempting to join the conference, including participant details.

### Returns

- `N/A`

\
\
<a name="on-participant-joined"></a>

## `onParticipantJoined(participantJoinedEvent)`

### Description

This callback method is triggered when a participant successfully joins the conference.

### Arguments

- `participantJoinedEvent`: [`ParticipantJoinedEvent`](./ParticipantJoinedEvent) - Event object representing the
  participant who joined the conference, including participant details.

### Returns

- `N/A`

\
\
<a name="on-participant-left"></a>

## `onParticipantLeft(participantLeftEvent)`

### Description

This callback method is triggered when a participant leaves the conference.

### Arguments

- `participantLeftEvent`: [`ParticipantLeftEvent`](./ParticipantLeftEvent) - Event object representing the
  participant who left the conference, including participant details.

### Returns

- `N/A`

\
\
<a name="on-participant-camera-video-added"></a>

## `onParticipantCameraVideoAdded(participantCameraVideoAddedEvent)`

### Description

This callback method is triggered when a participant's camera video is added to the conference or dialog.

### Arguments

- `participantCameraVideoAddedEvent`: [`ParticipantCameraVideoAddedEvent`](./ParticipantCameraVideoAddedEvent) - Event
  object representing the participant who added camera video track, along with said track.

### Returns

- `N/A`

\
\
<a name="on-participant-camera-video-removed"></a>

## `onParticipantCameraVideoRemoved(participantCameraVideoRemovedEvent)`

### Description

This callback method is triggered when a participant's camera video is removed from the conference or dialog.

### Arguments

- `participantCameraVideoRemovedEvent`: [`ParticipantCameraVideoRemovedEvent`](./ParticipantCameraVideoRemovedEvent) -
  Event object representing the participant who removed their camera video track.

### Returns

- `N/A`

\
\
<a name="on-participant-screen-share-added"></a>

## `onParticipantScreenShareAdded(participantScreenShareAddedEvent)`

### Description

This callback method is triggered when a participant starts sharing their screen during the conference or dialog.

### Arguments

- `participantScreenShareAddedEvent`: [`ParticipantScreenShareAddedEvent`](./ParticipantScreenShareAddedEvent) - Event
  object representing the participant who added screen share track, along with said track.

### Returns

- `N/A`

\
\
<a name="on-participant-screen-share-removed"></a>

## `onParticipantScreenShareRemoved(participantScreenShareRemovedEvent)`

### Description

This callback method is triggered when a participant stops sharing their screen during the conference or dialog.

### Arguments

- `participantScreenShareRemovedEvent`: [`ParticipantScreenShareRemovedEvent`](./ParticipantScreenShareRemovedEvent) -
  Event object representing the participant who removed their screen share track.

### Returns

- `N/A`

\
\
<a name="on-participant-muted"></a>

## `onParticipantMuted(participantMutedEvent)`

### Description

This callback method is triggered when a participant mutes themselves during the conference or dialog.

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

This callback method is triggered when a participant unmutes themselves during the conference or dialog.

### Arguments

- `participantUnmutedEvent`: [`ParticipantUnmutedEvent`](./ParticipantUnmutedEvent) - Event object representing the
  participant who unmuted themselves.

### Returns

- `N/A`

\
\
<a name="on-participant-deaf"></a>

## `onParticipantDeaf(participantDeafEvent)`

### Description

This callback method is triggered when a participant has been deafened in the conference.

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

This callback method is triggered when a participant has been undeafened in the conference.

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

This callback method is triggered when a participant has been blinded in the conference.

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

This callback method is triggered when a participant has been unblinded in the conference.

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

This callback method is triggered when a participant starts talking during the conference.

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

This callback method is triggered when a participant stops talking during the conference.

### Arguments

- `participantStoppedTalkingEvent`: [`ParticipantStoppedTalkingEvent`](./ParticipantStoppedTalkingEvent) - Event object
  representing the participant who stopped talking.

### Returns

- `N/A`

\
\
<a name="on-dialog-joined"></a>

## `onDialogJoined(dialogJoinedEvent)`

### Description

This callback method is triggered when the call is added to the dialog.

### Arguments

- `dialogJoinedEvent`: [`DialogJoinedEvent`](./DialogJoinedEvent) - Event object representing the dialog, including the
  dialog ID, remote participant, and the recording type.

### Returns

- `N/A`

\
\
<a name="on-dialog-left"></a>

## `onDialogLeft(dialogLeftEvent)`

### Description

This callback method is triggered when the call is removed from the dialog.

### Arguments

- `dialogLeftEvent`: [`DialogLeftEvent`](./DialogLeftEvent) - Event object containing details about how the dialog was
  left, including any error codes.

### Returns

- `N/A`

\
\
<a name="on-reconnecting"></a>

## `onReconnecting(reconnectingEvent)`

### Description

This callback method is triggered when the call initiates the reconnecting process.

### Arguments

- `reconnectingEvent`: [`ReconnectingEvent`](./ReconnectingEvent) - Event object representing the initiation of the
  call's reconnecting process. This event does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-reconnected"></a>

## `onReconnected(reconnectedEvent)`

### Description

This callback method is triggered when the call successfully reconnects.

### Arguments

- `reconnectedEvent`: [`ReconnectedEvent`](./ReconnectedEvent) - Event object representing the successful reconnection
  of the call. This event does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-participant-disconnected"></a>

## `onParticipantDisconnected(participantDisconnectedEvent)`

### Description

This callback method is triggered when a participant is disconnected from the conference or dialog.

### Arguments

- `participantDisconnectedEvent`: [`ParticipantDisconnectedEvent`](./ParticipantDisconnectedEvent) - Event object
  representing the participant who was disconnected from the conference or dialog.

### Returns

- `N/A`

\
\
<a name="on-participant-reconnected"></a>

## `onParticipantReconnected(participantReconnectedEvent)`

### Description

This callback method is triggered when a participant is reconnected to the conference or dialog.

### Arguments

- `participantReconnectedEvent`: [`ParticipantReconnectedEvent`](./ParticipantReconnectedEvent) - Event object
  representing the participant who has been reconnected to the conference or dialog.

### Returns

- `N/A`

\
\
<a name="on-call-recording-started"></a>

## `onCallRecordingStarted(callRecordingStartedEvent)`

### Description

This callback method is triggered when the call recording starts.

### Arguments

- `callRecordingStartedEvent`: [`CallRecordingStartedEvent`](./CallRecordingStartedEvent) - Event object containing
  details about the recording type when call recording is started.

### Returns

- `N/A`

\
\
<a name="on-call-recording-stopped"></a>

## `onCallRecordingStopped(callRecordingStoppedEvent)`

### Description

This callback method is triggered when the call recording stops.

### Arguments

- `callRecordingStoppedEvent`: [`CallRecordingStoppedEvent`](./CallRecordingStoppedEvent) - Event object indicating that
  the call recording has stopped. This event does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-conference-recording-started"></a>

## `onConferenceRecordingStarted(conferenceRecordingStartedEvent)`

### Description

This callback method is triggered when the conference recording starts.

### Arguments

- `conferenceRecordingStartedEvent`: [`ConferenceRecordingStartedEvent`](./ConferenceRecordingStartedEvent) - Event
  object containing details about the recording type when conference recording is started.

### Returns

- `N/A`

\
\
<a name="on-conference-recording-stopped"></a>

## `onConferenceRecordingStopped(conferenceRecordingStoppedEvent)`

### Description

This callback method is triggered when the conference recording stops.

### Arguments

- `conferenceRecordingStoppedEvent`: [`ConferenceRecordingStoppedEvent`](./ConferenceRecordingStoppedEvent) - Event
  object indicating that the conference recording has stopped. This event does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-dialog-recording-started"></a>

## `onDialogRecordingStarted(dialogRecordingStartedEvent)`

### Description

This callback method is triggered when the dialog recording starts.

### Arguments

- `dialogRecordingStartedEvent`: [`DialogRecordingStartedEvent`](./DialogRecordingStartedEvent) - Event object
  containing details about the recording type when dialog recording is started.

### Returns

- `N/A`

\
\
<a name="on-dialog-recording-stopped"></a>

## `onDialogRecordingStopped(dialogRecordingStoppedEvent)`

### Description

This callback method is triggered when the dialog recording stops.

### Arguments

- `dialogRecordingStoppedEvent`: [`DialogRecordingStoppedEvent`](./DialogRecordingStoppedEvent) - Event object
  indicating that the dialog recording has stopped. This event does not contain any additional data.

### Returns

- `N/A`

\
\
<a name="on-role-changed"></a>

## `onRoleChanged(roleChangedEvent)`

### Description

This callback method is triggered when the role of local participant has been changed.

### Arguments

- `roleChangedEvent`: [`RoleChangedEvent`](./RoleChangedEvent) - Event object
  representing the new role assigned to the local participant.

### Returns

- `N/A`

\
\
<a name="on-participant-role-changed"></a>

## `onParticipantRoleChanged(participantRoleChangedEvent)`

### Description

This callback method is triggered when another participant's role has been changed.

### Arguments

- `participantRoleChangedEvent`: [`ParticipantRoleChangedEvent`](./ParticipantRoleChangedEvent) - Event object
  representing the participant whose role has changed.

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

\
\
<a name="on-message-received"></a>

## `onMessageReceived(messageReceivedEvent)`

### Description

Method triggered when a message has been received. A message can be sent to a specific application call by invoking
the [Calls API endpoint](https://www.infobip.com/docs/api/channels/voice/calls/call-legs/call-send-message). Alternatively, messages can be sent to all WebRTC
participants in a conference or dialog by using the Calls API methods for sending a message to
a [conference](https://www.infobip.com/docs/api/channels/voice/calls/conference-calls/conference-send-message) or
a [dialog](https://www.infobip.com/docs/api/channels/voice/calls/dialog-calls/dialog-send-message).

### Arguments

- `messageReceivedEvent`: [`MessageReceivedEvent`](./MessageReceivedEvent) - Event object containing details about the message received.

### Returns

- `N/A`

\
\
<a name="on-machine-detection-finished"></a>

## `onMachineDetectionFinished(machineDetectionFinishedEvent)`

### Description

Method that is triggered
when [Automated Machine Detection (AMD)](https://www.infobip.com/docs/voice-and-video/calls#automated-machine-detection-understanding-calls-api)
has finished successfully. This event provides the detection result indicating whether a human or a machine answered the
call and a map of confidence scores for each detection class.

### Arguments

- `machineDetectionFinishedEvent`: [`MachineDetectionFinishedEvent`](./MachineDetectionFinishedEvent) - Event instance
  which contains the detection result and confidence ratings.

### Returns

- `N/A`

### Example

```java
@Override
public void onMachineDetectionFinished(MachineDetectionFinishedEvent machineDetectionFinishedEvent) {
    Log.d("InfobipRTC", "Machine detection finished with result: " + machineDetectionFinishedEvent.getDetectionResult());
}
```

\
\
<a name="on-machine-detection-failed"></a>

## `onMachineDetectionFailed(machineDetectionFailedEvent)`

### Description

Method that is triggered
when [Automated Machine Detection (AMD)](https://www.infobip.com/docs/voice-and-video/calls#automated-machine-detection-understanding-calls-api)
has failed containing the reason for the failure.

### Arguments

- `machineDetectionFailedEvent`: [`MachineDetectionFailedEvent`](./MachineDetectionFailedEvent) - Event instance which
  contains the reason for the failure.

### Returns

- `N/A`

### Example

```java
@Override
public void onMachineDetectionFailed(MachineDetectionFailedEvent machineDetectionFailedEvent) {
    Log.d("InfobipRTC", "Machine detection failed: " + machineDetectionFailedEvent.getReason());
}
```