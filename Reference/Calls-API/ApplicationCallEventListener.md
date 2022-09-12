- [`void onRinging(CallRingingEvent callRingingEvent)`](#on-ringing)
- [`void onEarlyMedia(CallEarlyMediaEvent callEarlyMediaEvent)`](#on-early-media)
- [`void onEstablished(CallEstablishedEvent callEstablishedEvent)`](#on-established)
- [`void onHangup(CallHangupEvent callHangupEvent)`](#on-hangup)
- [`void onError(ErrorEvent errorEvent)`](#on-error)
- [`void onCameraVideoAdded(CameraVideoAddedEvent cameraVideoAddedEvent)`](#on-camera-video-added)
- [`void onCameraVideoUpdated(CameraVideoUpdatedEvent cameraVideoUpdatedEvent)`](#on-camera-video-updated)
- [`void onCameraVideoRemoved()`](#on-camera-video-removed)
- [`void onScreenShareAdded(ScreenShareAddedEvent screenShareAddedEvent)`](#on-screen-share-added)
- [`void onScreenShareRemoved()`](#on-screen-share-removed)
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
\
\
<a name="on-ringing"></a>

## `void onRinging(CallRingingEvent callRingingEvent)`

### Description

Method that is triggered when a call is ringing

### Arguments

- `callRingingEvent`: [`CallRingingEvent`](./CallRingingEvent) - Event instance which is used when a call is ringing.
Does not contain any additional data.

### Returns

- `none`
\
\
<a name="on-early-media"></a>

## `void onEarlyMedia(CallEarlyMediaEvent callEarlyMediaEvent)`

### Description

Method that is triggered when there is media to be played before establishing a call.

### Arguments

- `callEarlyMediaEvent`: [`CallEarlyMediaEvent`](./CallEarlyMediaEvent) - Event instance which is used when there is media
to be played before establishing a call. Does not contain any additional data.

### Returns

- `none`
\
\
<a name="on-established"></a>

## `void onEstablished(CallEstablishedEvent callEstablishedEvent)`

### Description

Method that is triggered when a call is established.

### Arguments

- `callEstablishedEvent`: [`CallEstablishedEvent`](./CallEstablishedEvent) - Event instance which contains data relevant to
establishing a call. Contains local and remote RTC video track data.

### Returns

- `none`
\
\
<a name="on-hangup"></a>

## `void onHangup(CallHangupEvent callHangupEvent)`

### Description

Method that is triggered when a call has been hung up.
This covers both normal hang up and when a call has been hung up because of an error.

### Arguments

- `callHangupEvent`: [`CallHangupEvent`](./CallHangupEvent) - Event instance which contains data relevant to the hangup.
Contains data about the hangup error code, which informs if the call ended without an error or with a certain error (depending on the code).

### Returns

- `none`
\
\
<a name="on-error"></a>

## `void onError(ErrorEvent errorEvent)`

### Description

Method that is triggered when a call has encountered an error which does not hang up the call.

### Arguments

- `errorEvent`: [`ErrorEvent`](./ErrorEvent) - Event instance which contains data relevant to the error.
Contains data about the error code.

### Returns

- `none`
\
\
<a name="on-camera-video-added"></a>

## `void onCameraVideoAdded(CameraVideoAddedEvent cameraVideoAddedEvent)`

### Description

Method that is triggered when camera video has been added locally on a call.

### Arguments

- `cameraVideoAddedEvent`: [`CameraVideoAddedEvent`](./CameraVideoAddedEvent) - Event instance which contains the local camera RTC video track.

### Returns

- `none`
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

- `none`
\
\
<a name="on-camera-video-removed"></a>

## `void onCameraVideoRemoved()`

### Description

Method that is triggered when camera video has been removed locally on a call.

### Arguments

- `none`

### Returns

- `none`
\
\
<a name="on-screen-share-added"></a>

## `void onScreenShareAdded(ScreenShareAddedEvent screenShareAddedEvent)`

### Description

Method that is triggered when screen sharing has been started locally on a call.

### Arguments

- `screenShareAddedEvent`: [`ScreenShareAddedEvent`](./ScreenShareAddedEvent) - Event instance which contains the local screenshare
RTC video track.

### Returns

- `none`
\
\
<a name="on-screen-share-removed"></a>

## `void onScreenShareRemoved()`

### Description

Method that is triggered when screen sharing has been stopped locally on a call.

### Arguments

- `none`

### Returns

- `none`
\
\
<a name="on-conference-joined"></a>

## `void onConferenceJoined(ConferenceJoinedEvent conferenceJoinedEvent)`

### Description

Method that is triggered when the call has been added into a conference.

### Arguments

- `conferenceJoinedEvent`: [`ConferenceJoinedEvent`](./ConferenceJoinedEvent) - Event instance which contains data about the conference
that has been joined. Contains data about the conference id, name, and the participants already inside the conference.

### Returns

- `none`
\
\
<a name="on-conference-left"></a>

## `void onConferenceLeft(ConferenceLeftEvent conferenceLeftEvent)`

### Description

Method that is triggered when the call has been removed from a conference.

### Arguments

- `conferenceLeftEvent`: [`ConferenceLeftEvent`](./ConferenceLeftEvent) - Event instance which contains data about the manner in which
the conference has been left. Contains data about the error code that the conference has been left with, be it no error or other.

### Returns

- `none`
\
\
<a name="on-participant-joining"></a>

## `void onParticipantJoining(ParticipantJoiningEvent participantJoiningEvent)`

### Description

Method that is triggered when another participant is being added to the conference.

### Arguments

- `participantJoiningEvent`: [`ParticipantJoiningEvent`](./ParticipantJoiningEvent) - Event instance which contains data about the participant
that is currently trying to join the conference.

### Returns

- `none`
\
\
<a name="on-participant-joined"></a>

## `void onParticipantJoined(ParticipantJoinedEvent participantJoinedEvent)`

### Description

Method that is triggered when another participant has been added to the conference.

### Arguments

- `participantJoinedEvent`: [`ParticipantJoinedEvent`](./ParticipantJoinedEvent) - Event instance which contains data about the participant
that has joined the conference.

### Returns

- `none`
\
\
<a name="on-participant-left"></a>

## `void onParticipantLeft(ParticipantLeftEvent participantLeftEvent)`

### Description

Method that is triggered when another participant has left the conference.

### Arguments

- `participantLeftEvent`: [`ParticipantLeftEvent`](./ParticipantLeftEvent) - Event instance which contains data about the participant
that has left the conference.

### Returns

- `none`
\
\
<a name="on-participant-camera-video-added"></a>

## `void onParticipantCameraVideoAdded(ParticipantCameraVideoAddedEvent participantCameraVideoAddedEvent)`

### Description

Method that is triggered when another participant has added their camera video to the conference.

### Arguments

- `participantCameraVideoAddedEvent`: [`ParticipantCameraVideoAddedEvent`](./ParticipantCameraVideoAddedEvent) -
Event instance which contains data about the added remote camera video and which specific participant added it.

### Returns

- `none`
\
\
<a name="on-participant-camera-video-removed"></a>

## `void onParticipantCameraVideoRemoved(ParticipantCameraVideoRemovedEvent participantCameraVideoRemovedEvent)`

### Description

Method that is triggered when another participant has removed their camera video from the conference.

### Arguments

- `participantCameraVideoRemovedEvent`: [`ParticipantCameraVideoRemovedEvent`](./ParticipantCameraVideoRemovedEvent) -
Event instance which contains data describing which participant removed their camera video.

### Returns

- `none`
\
\
<a name="on-participant-screen-share-added"></a>

## `void onParticipantScreenShareAdded(ParticipantScreenShareAddedEvent participantScreenShareAddedEvent)`

### Description

Method that is triggered when another participant has shared their screen to the conference.

### Arguments

- `participantScreenShareAddedEvent`: [`ParticipantScreenShareAddedEvent`](./ParticipantScreenShareAddedEvent) -
Event instance which contains data about the added remote screenshare video and which specific participant added it.

### Returns

- `none`
\
\
<a name="on-participant-screen-share-removed"></a>

## `void onParticipantScreenShareRemoved(ParticipantScreenShareRemovedEvent participantScreenShareRemovedEvent)`

### Description

Method that is triggered when another participant has removed their shared screen from the conference.

### Arguments

- `participantScreenShareRemovedEvent`: [`ParticipantScreenShareRemovedEvent`](./ParticipantScreenShareRemovedEvent) -
Event instance which contains data describing which participant removed their screenshare video.

### Returns

- `none`
\
\
<a name="on-participant-muted"></a>

## `void onParticipantMuted(ParticipantMutedEvent participantMutedEvent)`

### Description

Method that is triggered when another participant has been muted in the conference.

### Arguments

- `participantMutedEvent`: [`ParticipantMutedEvent`](./ParticipantMutedEvent) - Event instance which contains data describing which participant
has been muted.

### Returns

- `none`
\
\
<a name="on-participant-unmuted"></a>

## `void onParticipantUnmuted(ParticipantUnmutedEvent participantUnmutedEvent)`

### Description

Method that is triggered when another participant has been unmuted in the conference.

### Arguments

- `participantUnmutedEvent`: [`ParticipantUnmutedEvent`](./ParticipantUnmutedEvent) - Event instance which contains data describing which participant
has been unmuted.

### Returns

- `none`
\
\
<a name="on-participant-deaf"></a>

## `void onParticipantDeaf(ParticipantDeafEvent participantDeafEvent)`

### Description

Method that is triggered when another participant has been deafened in the conference.

### Arguments

- `participantDeafEvent`: [`ParticipantDeafEvent`](./ParticipantDeafEvent) - Event instance which contains data describing which participant
has been deafened.

### Returns

- `none`
\
\
<a name="on-participant-undeaf"></a>

## `void onParticipantUndeaf(ParticipantUndeafEvent participantUndeafEvent)`

### Description

Method that is triggered when another participant has been undeafened in the conference.

### Arguments

- `participantUndeafEvent`: [`ParticipantUndeafEvent`](./ParticipantUndeafEvent) - Event instance which contains data describing which participant
has been undeafened.

### Returns

- `none`
\
\
<a name="on-participant-started-talking"></a>

## `void onParticipantStartedTalking(ParticipantStartedTalkingEvent participantStartedTalkingEvent)`

### Description

Method that is triggered when another participant starts talking in the conference.

### Arguments

- `participantStartedTalkingEvent`: [`ParticipantStartedTalkingEvent`](./ParticipantStartedTalkingEvent) - Event instance which contains data
which participant has started talking.

### Returns

- `none`
\
\
<a name="on-participant-stopped-talking"></a>

## `void onParticipantStoppedTalking(ParticipantStoppedTalkingEvent participantStoppedTalkingEvent)`

### Description

Method that is triggered when another participant stops talking in the conference.

### Arguments

- `participantStoppedTalkingEvent`: [`ParticipantStoppedTalkingEvent`](./ParticipantStoppedTalkingEvent) - Event instance which contains data
which participant has stopped talking.

### Returns

- `none`
