Infobip RTC is an Android SDK which enables you to take advantage of Infobip platform by giving you the ability to
enrich your Android applications with real-time communications in minimum time, while you focus on your application's
user experience and business logic. We currently support audio and video calls between two web or app users, and phone
calls between a web or an app user and actual phone device.

We have prepared few tutorials for you to get you started:

- Prerequisites
    - [First-time setup](Setup)
    - [Getting the SDK](Getting-the-SDK)
    - [Authentication](Authentication)
    - [Permissions](Permissions)
    - [Getting-InfobipRTC-Client](Getting-InfobipRTC-Client)
- [Video Distribution](Video-distribution)
- [Local video filters](Local-video-filters)
- [Integration with Calls API](Integration-with-Calls-API)
- [Network quality events](Network-Quality-Events)
- [Audio device manager](Audio-Device-Manager)
- [Getting FCM details](Getting-FCM-Details)
- [Handling call reconnects](Handling-Reconnects)
- [Screen share](Screen-Share)

There is also one-stop [Quick Start Guide](https://github.com/infobip/infobip-rtc-android) that will give you everything
you need to start building awesome RTC-enabled apps.

---

Following the major release of our new **RTC SDK 2.0**, we are deprecating the SDK 1.x releases. The SDK 1.x will be
**out of service on 31/10/2023**. To migrate from RTC SDK 1.x to 2.x, consult our migration guides:

- [Migration overview](Migration-overview)
- [WebRTC calls](WebRTC-to-WebRTC-calls-migration-guide)
- [Phone calls](WebRTC-to-Phone-calls-migration-guide)

---

Reference documentation is also available:

- [InfobipRTC](InfobipRTC)

- [Call](Call)
- [IncomingCall](IncomingCall)
- [CallRequest](CallRequest)
- [CallOptions](CallOptions)
- [CallEventListener](CallEventListener)

- [WebrtcCall](WebrtcCall)
- [IncomingWebrtcCall](IncomingWebrtcCall)
- [CallWebrtcRequest](CallWebrtcRequest)
- [WebrtcCallOptions](WebrtcCallOptions)
- [WebrtcCallEventListener](WebrtcCallEventListener)

- [PhoneCall](PhoneCall)
- [CallPhoneRequest](CallPhoneRequest)
- [PhoneCallOptions](PhoneCallOptions)
- [PhoneCallEventListener](PhoneCallEventListener)

- [ViberCall](ViberCall)
- [CallViberRequest](CallViberRequest)
- [ViberCallOptions](ViberCallOptions)
- [ViberCallEventListener](ViberCallEventListener)

- [WhatsAppCall](WhatsAppCall)
- [CallWhatsAppRequest](CallWhatsAppRequest)
- [WhatsAppCallOptions](WhatsAppCallOptions)
- [WhatsAppCallEventListener](WhatsAppCallEventListener)

- [RoomCall](RoomCall)
- [RoomRequest](RoomRequest)
- [RoomOptions](RoomOptions)
- [RoomCallEventListener](RoomCallEventListener)

- [ApplicationCall](ApplicationCall)
- [IncomingApplicationCall](IncomingApplicationCall)
- [CallApplicationRequest](CallApplicationRequest)
- [ApplicationCallOptions](ApplicationCallOptions)
- [ApplicationCallEventListener](ApplicationCallEventListener)
- [IncomingApplicationCallEventListener](IncomingApplicationCallEventListener)
- [InfobipCallsConfiguration](InfobipCallsConfiguration)

- [VideoOptions](VideoOptions)
- [VideoFilter](VideoFilter)
- [VideoFilterManager](VideoFilterManager)
- [VideoMode](VideoMode)

- [AudioOptions](AudioOptions)
- [AudioQualityMode](AudioQualityMode)
- [DeclineOptions](DeclineOptions)
- [CameraOrientation](CameraOrientation)
- [RecordingOptions](RecordingOptions)
- [RecordingType](RecordingType)
- [VideoRecordingQuality](VideoRecordingQuality)
- [MachineDetectionOptions](MachineDetectionOptions)

- [DataChannel](DataChannel)
- [DataChannelEventListener](DataChannelEventListener)
- [SendTextListener](SendTextListener)

- [CallEarlyMediaEvent](CallEarlyMediaEvent)
- [CallRingingEvent](CallRingingEvent)
- [CallEstablishedEvent](CallEstablishedEvent)
- [CallHangupEvent](CallHangupEvent)
- [ErrorEvent](ErrorEvent)

- [ConferenceJoinedEvent](ConferenceJoinedEvent)
- [ConferenceLeftEvent](ConferenceLeftEvent)
- [RoomJoinedEvent](RoomJoinedEvent)
- [RoomLeftEvent](RoomLeftEvent)
- [ParticipantJoiningEvent](ParticipantJoiningEvent)
- [ParticipantJoinedEvent](ParticipantJoinedEvent)
- [ParticipantLeftEvent](ParticipantLeftEvent)
- [ParticipantMutedEvent](ParticipantMutedEvent)
- [ParticipantUnmutedEvent](ParticipantUnmutedEvent)
- [ParticipantDeafEvent](ParticipantDeafEvent)
- [ParticipantUndeafEvent](ParticipantUndeafEvent)
- [ParticipantBlindedEvent](ParticipantBlindedEvent)
- [ParticipantUnblindedEvent](ParticipantUnblindedEvent)
- [ParticipantStartedTalkingEvent](ParticipantStartedTalkingEvent)
- [ParticipantStoppedTalkingEvent](ParticipantStoppedTalkingEvent)
- [CameraVideoAddedEvent](CameraVideoAddedEvent)
- [CameraVideoUpdatedEvent](CameraVideoUpdatedEvent)
- [CameraVideoRemovedEvent](CameraVideoRemovedEvent)
- [ScreenShareAddedEvent](ScreenShareAddedEvent)
- [ScreenShareRemovedEvent](ScreenShareRemovedEvent)
- [ParticipantCameraVideoAddedEvent](ParticipantCameraVideoAddedEvent)
- [ParticipantCameraVideoRemovedEvent](ParticipantCameraVideoRemovedEvent)
- [ParticipantScreenShareAddedEvent](ParticipantScreenShareAddedEvent)
- [ParticipantScreenShareRemovedEvent](ParticipantScreenShareRemovedEvent)
- [DialogJoinedEvent](DialogJoinedEvent)
- [DialogLeftEvent](DialogLeftEvent)
- [TextDeliveredEvent](TextDeliveredEvent)
- [TextReceivedEvent](TextReceivedEvent)
- [BroadcastTextReceivedEvent](BroadcastTextReceivedEvent)
- [CallRecordingStartedEvent](CallRecordingStartedEvent)
- [CallRecordingStoppedEvent](CallRecordingStoppedEvent)
- [ConferenceRecordingStartedEvent](ConferenceRecordingStartedEvent)
- [ConferenceRecordingStoppedEvent](ConferenceRecordingStoppedEvent)
- [DialogRecordingStartedEvent](DialogRecordingStartedEvent)
- [DialogRecordingStoppedEvent](DialogRecordingStoppedEvent)
- [RoomRecordingStartedEvent](RoomRecordingStartedEvent)
- [RoleChangedEvent](RoleChangedEvent)
- [ParticipantRoleChangedEvent](ParticipantRoleChangedEvent)
- [StartedTalkingEvent](StartedTalkingEvent)
- [StoppedTalkingEvent](StoppedTalkingEvent)
- [TalkingWhileMutedEvent](TalkingWhileMutedEvent)
- [MessageReceivedEvent](MessageReceivedEvent)
- [MachineDetectionFinishedEvent](MachineDetectionFinishedEvent)
- [MachineDetectionFailedEvent](MachineDetectionFailedEvent)

- [AudioStats](AudioStats)
- [TotalMediaStats](TotalMediaStats)
- [CurrentMediaStats](CurrentMediaStats)

- [Participant](Participant)
- [ParticipantState](ParticipantState)
- [ParticipantMedia](ParticipantMedia)

- [Endpoint](Endpoint)
- [EndpointType](EndpointType)
- [WebrtcEndpoint](WebrtcEndpoint)
- [PhoneEndpoint](PhoneEndpoint)
- [SipEndpoint](SipEndpoint)
- [WebsocketEndpoint](WebsocketEndpoint)
- [WhatsAppEndpoint](WhatsAppEndpoint)
- [WhatsAppDestination](WhatsAppDestination)

- [Role](Role)
- [RoleType](RoleType)
- [DefaultRole](DefaultRole)
- [ListenerRole](ListenerRole)
- [MonitorRole](MonitorRole)
- [AdvisorRole](AdvisorRole)
- [AuditorRole](AuditorRole)

- [Audio](Audio)
- [Video](Video)
- [RTCVideoTrack](RTCVideoTrack)
- [VideoRenderer](VideoRenderer)
- [RemoteVideo](RemoteVideo)
- [ScreenCapturer](ScreenCapturer)
- [CallStatus](CallStatus)
- [ErrorCode](ErrorCode)
- [DisablePushNotificationResult](DisablePushNotificationResult)
- [EnablePushNotificationResult](EnablePushNotificationResult)
- [EventListener](EventListener)
- [Status](Status)
- [VideoRemovalReason](VideoRemovalReason)
- [RecordingState](RecordingState)

- [NetworkQuality](NetworkQuality)
- [NetworkQualityChangedEvent](NetworkQualityChangedEvent)
- [ParticipantNetworkQualityChangedEvent](ParticipantNetworkQualityChangedEvent)
- [RemoteNetworkQualityChangedEvent](RemoteNetworkQualityChangedEvent)
- [NetworkQualityEventListener](NetworkQualityEventListener)
- [ParticipantNetworkQualityEventListener](ParticipantNetworkQualityEventListener)
- [RemoteNetworkQualityEventListener](RemoteNetworkQualityEventListener)

- [ReconnectedEvent](ReconnectedEvent)
- [ReconnectingEvent](ReconnectingEvent)
- [ParticipantDisconnectedEvent](ParticipantDisconnectedEvent)
- [ParticipantReconnectedEvent](ParticipantReconnectedEvent)
- [RemoteDisconnectedEvent](RemoteDisconnectedEvent)
- [RemoteReconnectedEvent](RemoteReconnectedEvent)

- [AudioDevice](AudioDevice)
- [AudioDeviceType](AudioDeviceType)
- [AudioDeviceManager](AudioDeviceManager)
- [ActiveAudioDeviceChangedEvent](ActiveAudioDeviceChangedEvent)
- [AvailableAudioDevicesChangedEvent](AvailableAudioDevicesChangedEvent)
- [AudioDeviceEventListener](AudioDeviceEventListener)

- [MissingPermissionsException](MissingPermissionsException)
- [IllegalStatusException](IllegalStatusException)
- [CallInProgressException](CallInProgressException)
- [InvalidCustomDataException](InvalidCustomDataException)
- [InvalidDestinationException](InvalidDestinationException)
- [NoInternetConnectionException](NoInternetConnectionException)
- [InvalidTokenException](InvalidTokenException)
- [ExpiredTokenException](ExpiredTokenException)
