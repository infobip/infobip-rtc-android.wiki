### Description
In order to [*join the conference*](./InfobipRTC#joinConference), you have to create [*ConferenceRequest*](./ConferenceRequest) object, with ConferenceEventListener as a parameter. 
There you should configure event handler for conference events.

* [`void onJoined(JoinedEvent joinedEvent)`](#onJoined)
* [`void onLeft(LeftEvent leftEvent)`](#onLeft)
* [`void onUserJoined(UserJoinedEvent userJoinedEvent)`](#onUserJoined)
* [`void onUserLeft(UserLeftEvent userLeftEvent)`](#onUserLeft)
* [`void onUserMuted(UserMutedEvent userMutedEvent)`](#onUserMuted)
* [`void onUserUnmuted(UserUnmutedEvent userUnmutedEvent)`](#onUserUnmuted)
* [`void onError(ErrorEvent errorEvent)`](#onError)
\
\
<a name="onJoined"></a>
## `onJoined(joinedEvent)`

### Description
Method that fires when the user enters the conference room.

### Arguments
* `joinedEvent`: [*joinedEvent*](./JoinedEvent) - Event instance with all relevant data.

### Returns
none
\
\
<a name="onLeft"></a>
## `onLeft(leftEvent)`

### Description
Method that fires when a user left the room.

### Arguments
* `leftEvent`: [*leftEvent*](./LeftEvent) - Event instance with all relevant data.

### Returns
none
\
\
<a name="onUserJoined"></a>
## `onUserJoined(userJoinedEvent)`

### Description
Method that fires when another user joined the conference room.

### Arguments
* `userJoinedEvent`: [*userJoinedEvent*](./UserJoinedEvent) - Event instance with all relevant data.

### Returns
none
\
\
<a name="onUserLeft"></a>
## `onUserLeft(userLeftEvent)`

### Description
Method that fires when another user left the conference room.

### Arguments
* `userLeftEvent`: [*userLeftEvent*](./UserLeftEvent) - Event instance with all relevant data.

### Returns
none
\
\
<a name="onUserMuted"></a>
## `onUserMuted(userMutedEvent)`

### Description
Method that fires when another user muted himself.

### Arguments
* `userMutedEvent`: [*userMutedEvent*](./UserMutedEvent) - Received event with all relevant data.

### Returns
none
\
\
<a name="onUserUnmuted"></a>
## `onUserUnmuted(userUnmutedEvent)`

### Description
Method that fires when another user unmuted himself.

### Arguments
* `userUnmutedEvent`: [*userUnmutedEvent*](./UserUnmutedEvent) - Received event with all relevant data.

### Returns
none
\
\
<a name="onError"></a>
## `onError(errorEvent)`

### Description
Method that fires when some error occurs during conference call.

### Arguments
* `errorEvent`: [*errorEvent*](./ErrorEvent) - Event instance with all relevant data.

### Returns
none
