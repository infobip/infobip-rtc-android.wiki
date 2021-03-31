* [`String id()`](#id)
* [`ConferenceStatus status()`](#status)
* [`void leave()`](#leave)
* [`void setEventListener(ConferenceEventListener conferenceEventListener)`](#setEventListener)
* [`void mute(boolean shouldMute)`](#mute)
* [`boolean muted()`](#muted)
* [`void speakerphone(boolean enabled)`](#speakerphone)
* [`boolean speakerphone()`](#isSpeakerphone)
* [`List<User> users`](#users)
* [`Date startTime()`](#startTime)
* [`Date joinTime()`](#joinTime)
* [`Date endTime()`](#endTime)\
\
\
<a name="id"></a>
## `id()`

### Description
Returns ID of a conference, an identifier for every conference room on Infobip RTC platform.

### Arguments
none

### Returns
[`String`](https://developer.android.com/reference/java/lang/String) - Conference ID.

### Example
```
String token = obtainToken();
String conferenceId = "conference-demo"
ConferenceRequest conferenceRequest = new ConferenceRequest(
    getApplicationContext(), 
    conferenceId, 
    token, 
    new ConferenceEventListener() { @Override
        public void onJoined(JoinedEvent joinedEvent) {
            Toast.makeText(getApplicationContext(), "You have joined the conference!", Toast.LENGTH_LONG);
        }
    
        @Override
        public void onUserJoined(UserJoinedEvent userJoinedEvent) {
            Toast.makeText(getApplicationContext(), "User joined the conference!", Toast.LENGTH_LONG);
        }
    
        @Override
        public void onUserMuted(UserMutedEvent userMutedEvent) {
            Toast.makeText(getApplicationContext(), "User muted himself!", Toast.LENGTH_LONG);
        }
    
        @Override
        public void onUserUnmuted(UserUnmutedEvent userUnmutedEvent) {
            Toast.makeText(getApplicationContext(), "User unmuted himself!", Toast.LENGTH_LONG);
        }
    
        @Override
        public void onUserLeft(UserLeftEvent userLeftEvent) {
            Toast.makeText(getApplicationContext(), "User left the conference!", Toast.LENGTH_LONG);
        }
    
        @Override
        public void onLeft(LeftEvent leftEvent) {
            Toast.makeText(getApplicationContext(), "You left the conference!", Toast.LENGTH_LONG);
        }
    
        @Override
        public void onError(ErrorEvent errorEvent) {
            Toast.makeText(getApplicationContext(), "Conference error!", Toast.LENGTH_LONG);
        }
    };);
Conference conference = InfobipRTC.joinConference(conferenceRequest);
Toast.makeText(getApplicationContext(), "Conference ID: " + conference.id(), Toast.LENGTH_LONG);
```
\
\
<a name="status"></a>
## `status()`

### Description
Returns current conference status.

### Arguments
none

### Returns
[`ConferenceStatus`](./ConferenceStatus) - Conference status.

### Example
```
Conference conference = InfobipRTC.joinConference(conferenceRequest);
Toast.makeText(getApplicationContext(), "Conference status: " + conference.status(), Toast.LENGTH_LONG);
```
\
\
<a name="leave"></a>
## `leave()`

### Description
Leaves the conference, which ends up by following events: user receiving left event, and other conference call participants receives userLeft event.

### Arguments
none

### Returns
none

### Example
```
Conference conference = InfobipRTC.joinConference(conferenceRequest);
conference.leave();
```
\
\
<a name="setEventListener"></a>
## `setEventListener(conferenceEventListener)`

### Description
Configures event handler for [*conference events*](./Events).

### Arguments
* `conferenceEventListener`: [*ConferenceEventListener*](./ConferenceEventListener) - Interface that should be implemented in order to handle conference events properly.

### Returns
none

### Example
```
conference.setEventListener(new ConferenceEventListener() { 
    @Override
    public void onJoined(JoinedEvent joinedEvent) {
        Toast.makeText(getApplicationContext(), "You have joined the conference!", Toast.LENGTH_LONG);
    }

    @Override
    public void onUserJoined(UserJoinedEvent userJoinedEvent) {
        Toast.makeText(getApplicationContext(), "User joined the conference!", Toast.LENGTH_LONG);
    }

    @Override
    public void onUserMuted(UserMutedEvent userMutedEvent) {
        Toast.makeText(getApplicationContext(), "User muted himself!", Toast.LENGTH_LONG);
    }

    @Override
    public void onUserUnmuted(UserUnmutedEvent userUnmutedEvent) {
        Toast.makeText(getApplicationContext(), "User unmuted himself!", Toast.LENGTH_LONG);
    }

    @Override
    public void onUserLeft(UserLeftEvent userLeftEvent) {
        Toast.makeText(getApplicationContext(), "User left the conference!", Toast.LENGTH_LONG);
    }

    @Override
    public void onLeft(LeftEvent leftEvent) {
        Toast.makeText(getApplicationContext(), "You left the conference!", Toast.LENGTH_LONG);
    }

    @Override
    public void onError(ErrorEvent errorEvent) {
        Toast.makeText(getApplicationContext(), "Conference error!", Toast.LENGTH_LONG);
    }
});
```
\
\
<a name="mute"></a>
## `mute(shouldMute)`

### Description
Toggles mute option.

### Arguments
`shouldMute`: *boolean* - Whether the conference should be muted after this action or not.

### Returns
none

### Example
```
Conference conference = InfobipRTC.joinConference(conferenceRequest);
conference.mute(true);
```

<a name="speakerphone"></a>
## `speakerphone(enabled)`

### Description
Toggles whether the sound should be played on the speakerphone or not. When the conference is started, the speakerphone is disabled by default.

### Arguments
`enabled`: *boolean* - Whether sound should be played on the speakerphone or not.

### Returns
none

### Example
```
Conference conference = InfobipRTC.joinConference(conferenceRequest);
conference.speakerphone(true);
```
\
\
<a name="muted"></a>
## `muted()`

### Description
Returns information whether user's audio is muted or not.

### Arguments
none

### Returns
[`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Is audio muted

### Example
```
Conference conference = InfobipRTC.joinConference(conferenceRequest);
conference.mute(true);
String muted = conference.muted() ? "muted" : "not muted";
Toast.makeText(getApplicationContext(), "Audio is " + muted , Toast.LENGTH_LONG);
```
\
\
<a name="isSpeakerphone"></a>
## `speakerphone()`

### Description
Returns information whether speakerphone is enabled or not.

### Arguments
none

### Returns
[`boolean`](https://developer.android.com/reference/java/lang/Boolean) - Is speakerphone on.

### Example
```
Conference conference = InfobipRTC.joinConference(conferenceRequest);
String speakerphoneOn = conference.speakerphone() ? "on" : "off";
Toast.makeText(getApplicationContext(), "Speakerphone is " + speakerphoneOn, Toast.LENGTH_LONG);
```
\
\
<a name="startTime"></a>
## `startTime()`

### Description
Returns time when the user started joining the conference.

### Arguments
none

### Returns

[`Date`](https://developer.android.com/reference/java/util/Date) - Time when `joinConference` method is called.

### Example
```
OutgoingConference conference = InfobipRTC.conference(conferenceRequest);
Toast.makeText(getApplicationContext(), "Start time: " + conference.startTime(), Toast.LENGTH_LONG).show();
```
\
\
<a name="endTime"></a>
## `endTime()`

### Description

Returns time when the user left the conference. Initially, endTime is `null`.

### Arguments
none

### Returns

[`Date`](https://developer.android.com/reference/java/util/Date) -Time when `LeftEvent` is fired.

### Example
```
OutgoingConference conference = InfobipRTC.conference(conferenceRequest);
Toast.makeText(getApplicationContext(), "End time: " + conference.endTime(), Toast.LENGTH_LONG).show();
```
\
\
<a name="joinTime"></a>
## `joinTime()`

### Description

Returns time when the user joined the conference.

### Arguments
none

### Returns

[`Date`](https://developer.android.com/reference/java/util/Date) - Time when `JoinedEvent` is fired.

### Example
```
OutgoingConference conference = InfobipRTC.conference(conferenceRequest);
Toast.makeText(getApplicationContext(), "Join time: " + conference.joinTime(), Toast.LENGTH_LONG).show();
```
\
\
<a name="users"></a>
## `List<User> users()`

### Description
Returns already joined users in this conference room.

### Arguments
none

### Returns
[`List<User>`](./User) - List of users

### Example
```
OutgoingConference conference = InfobipRTC.conference(conferenceRequest);
Toast.makeText(getApplicationContext(), "Number of users in conference is: " + conference.users().size(), Toast.LENGTH_LONG).show();
```
