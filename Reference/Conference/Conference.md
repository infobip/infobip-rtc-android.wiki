- [`String id()`](#id)
- [`ConferenceStatus status()`](#status)
- [`void leave()`](#leave)
- [`void setEventListener(ConferenceEventListener conferenceEventListener)`](#set-event-listener)
- [`ConferenceEventListener getEventListener()`](#get-event-listener)
- [`void mute(boolean shouldMute)`](#mute)
- [`boolean muted()`](#muted)
- [`void speakerphone(boolean enabled)`](#speakerphone)
- [`boolean speakerphone()`](#is-speakerphone)
- [`List<ConferenceUser> users()`](#users)
- [`Date startTime()`](#start-time)
- [`Date joinTime()`](#join-time)
- [`Date endTime()`](#end-time)

<a name="id"></a>

## `id()`

### Description

Returns a unique conference identifier on Infobip RTC platform.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Conference ID.

### Example

```java
String token = obtainToken();
String conferenceId = "conference-demo";
ConferenceEventListener conferenceEventListener = new DefaultConferenceEventListener();
ConferenceRequest conferenceRequest = new ConferenceRequest(getApplicationContext(), conferenceId, token, conferenceEventListener);
Conference conference = InfobipRTC.joinConference(conferenceRequest);
Toast.makeText(getApplicationContext(), String.format("Conference ID: %s", conference.id()), Toast.LENGTH_LONG).show();
```

<a name="status"></a>

## `status()`

### Description

Returns the status of the conference call.

### Arguments

- `none`

### Returns

- [`ConferenceStatus`](./ConferenceStatus) - Conference status.

### Example

```java
Conference conference = InfobipRTC.getActiveConference();
Toast.makeText(getApplicationContext(), String.format("Conference status: %s", conference.status()), Toast.LENGTH_LONG).show();
```

<a name="leave"></a>

## `leave()`

### Description

Leaves the conference, which results in the following events:

- user who left the conference room receives the [`LeftEvent`](./LeftEvent)
- all other users that remained in the conference room receive the [`UserLeftEvent`](./UserLeftEvent) containing the
  identity of the user that left the conference room

### Arguments

- `none`

### Returns

- `none`

### Example

```java
String token = obtainToken();
String conferenceId = "conference-demo";
ConferenceEventListener conferenceEventListener = new DefaultConferenceEventListener();
ConferenceRequest conferenceRequest = new ConferenceRequest(getApplicationContext(), conferenceId, token, conferenceEventListener);
Conference conference = InfobipRTC.joinConference(conferenceRequest);
conference.leave();
```

<a name="set-event-listener"></a>

## `setEventListener(conferenceEventListener)`

### Description

Configures event handler for [`conference events`](./Events).

### Arguments

- `conferenceEventListener`: [`ConferenceEventListener`](./ConferenceEventListener) - Interface that should be
  implemented in order to receive and handle conference events properly.

### Returns

- `none`

### Example

```java
conference.setEventListener(new ConferenceEventListener() {
    @Override
    public void onJoined(JoinedEvent joinedEvent) {
        Toast.makeText(getApplicationContext(), String.format("You have joined the conference. Number of users in the conference is: %d",
        joinedEvent.getUsers().size()), Toast.LENGTH_LONG).show();
    }
    
    @Override
    public void onLeft(LeftEvent leftEvent) {
        Toast.makeText(getApplicationContext(), String.format("You have left the conference. Status: %s", leftEvent.getErrorCode().getName()),
        Toast.LENGTH_LONG).show();
    } 
    
    @Override
    public void onUserJoined(UserJoinedEvent userJoinedEvent) {    
        Toast.makeText(getApplicationContext(), String.format("%s joined the conference.", userJoinedEvent.getUser().getIdentity()), Toast.LENGTH_LONG).show();
    } 
    
    @Override
    public void onUserMuted(UserMutedEvent userMutedEvent) {
        Toast.makeText(getApplicationContext(), String.format("%s muted their audio.", userMutedEvent.getUser().getIdentity()), Toast.LENGTH_LONG).show();
    } 
    
    @Override
    public void onUserUnmuted(UserUnmutedEvent userUnmutedEvent) {
        Toast.makeText(getApplicationContext(), String.format("%s unmuted their audio.", userUnmutedEvent.getUser().getIdentity()), Toast.LENGTH_LONG).show();
    }
    
    @Override
    public void onUserLeft(UserLeftEvent userLeftEvent) {
        Toast.makeText(getApplicationContext(), String.format("%s left the conference.", userLeftEvent.getUser().getIdentity()), Toast.LENGTH_LONG).show();
    }
    
    @Override
    public void onError(ErrorEvent errorEvent) {
        Toast.makeText(getApplicationContext(), String.format("Conference error: %s.", errorEvent.getErrorCode().getDescription()), Toast.LENGTH_LONG).show();
    }
});
```

<a name="get-event-listener"></a>

## `getEventListener()`

### Description

Returns event handler for [`conference events`](./Events).

### Arguments

- `none`

### Returns

- [`ConferenceEventListener`](./ConferenceEventListener) -
  Interface that should be implemented in order to handle conference events properly.

### Example

```java
String token = obtainToken();
ConferenceRequest conferenceRequest = new ConferenceRequest(
    getApplicationContext(),
    "conference-demo",
    token,
    new DefaultConferenceEventListener()
);
Conference conference = InfobipRTC.joinConference(conferenceRequest);
ConferenceEventListener conferenceEventListener = conference.getEventListener();
```

<a name="mute"></a>

## `mute(shouldMute)`

### Description

Controls whether the user's audio in the conference call should be muted after this action. Disabled by default.

### Arguments

- `shouldMute`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the audio should be
  muted, otherwise `false`.

### Returns

- `none`

### Example

```java
conference.mute(true);
```

<a name="speakerphone"></a>

## `speakerphone(enabled)`

### Description

Controls whether the audio should be played on the speakerphone. Disabled by default.

### Arguments

- `enabled`: [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the audio should be
  played on speakerphone, otherwise `false`.

### Returns

- `none`

### Example

```java
conference.speakerphone(true);
```

<a name="muted"></a>

## `muted()`

### Description

Returns information whether the user's audio in the conference is muted.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the audio is muted,
  otherwise `false`.

### Example

```java
Conference conference = InfobipRTC.getActiveConference();
// toggle audio depending on the current state
conference.mute(!conference.muted());
```

<a name="is-speakerphone"></a>

## `speakerphone()`

### Description

Returns information whether speakerphone is enabled.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if the speakerphone is enabled,
  otherwise `false`.

### Example

```java
Conference conference = InfobipRTC.getActiveConference();
// toggle speakerphone depending on the current state
conference.speakerphone(!conference.speakerphone());
```

<a name="start-time"></a>

## `startTime()`

### Description

Returns the time when the user started joining the conference room.

### Arguments

- `none`

### Returns

- [`Date`](https://developer.android.com/reference/java/util/Date) -Time when
  the [`joinConference`](./InfobipRTC#joinConference) method is called. `null` if the user has not initiated the process
  of joining the conference call yet.

### Example

```java
String token = obtainToken();
String conferenceId = "conference-demo";
ConferenceEventListener conferenceEventListener = new DefaultConferenceEventListener();
ConferenceRequest conferenceRequest = new ConferenceRequest(getApplicationContext(), conferenceId, token, conferenceEventListener);
Conference conference = InfobipRTC.joinConference(conferenceRequest);

Toast.makeText(getApplicationContext(), String.format("Start time: %s", conference.startTime()), Toast.LENGTH_LONG).show();
```

<a name="join-time"></a>

## `joinTime()`

### Description

Returns the time when the user joined the conference room.

### Arguments

- `none`

### Returns

- [`Date`](https://developer.android.com/reference/java/util/Date) - Time when the user joined the conference
  call ([`JoinedEvent`](./JoinedEvent) was fired). `null` if the user has not joined the conference call yet.

### Example

```java
String token = obtainToken();
String conferenceId = "conference-demo";
ConferenceEventListener conferenceEventListener = new DefaultConferenceEventListener();
ConferenceRequest conferenceRequest = new ConferenceRequest(getApplicationContext(), conferenceId, token, conferenceEventListener);
Conference conference = InfobipRTC.joinConference(conferenceRequest);

conference.setEventListener(new DefaultConferenceEventListener() { 
    @Override
    public void onJoined(JoinedEvent joinedEvent) {
        Toast.makeText(getApplicationContext(), String.format("Join time: %s", conference.joinTime()), Toast.LENGTH_LONG).show();
    }
});
```

<a name="end-time"></a>

## `endTime()`

### Description

Returns time when the user left the conference room.

### Arguments

- `none`

### Returns

- [`Date`](https://developer.android.com/reference/java/util/Date) -Time when the user left the conference
  call ([`LeftEvent`](./LeftEvent) or [`ErrorEvent`](./ErrorEvent) was fired). `null` if the user is still in the
  conference.

### Example

```java
String token = obtainToken();
String conferenceId = "conference-demo";
ConferenceEventListener conferenceEventListener = new DefaultConferenceEventListener();
ConferenceRequest conferenceRequest = new ConferenceRequest(getApplicationContext(), conferenceId, token, conferenceEventListener);
Conference conference = InfobipRTC.joinConference(conferenceRequest);

conference.setEventListener(new DefaultConferenceEventListener() { 
    @Override
    public void onLeft(LeftEvent leftEvent) {
        Toast.makeText(getApplicationContext(), String.format("End time: %s", conference.endTime()), Toast.LENGTH_LONG).show();
    }

    @Override
    public void onError(ErrorEvent errorEvent) {
        Toast.makeText(getApplicationContext(), String.format("End time: %s", conference.endTime()), Toast.LENGTH_LONG).show();
    }
});
```

<a name="users"></a>

## `List<ConferenceUser> users()`

### Description

Returns the list of all users that are currently in the conference room.

### Arguments

- `none`

### Returns

- [`List<ConferenceUser>`](./ConferenceUser) - List of conference users.

### Example

```java
String token = obtainToken();
String conferenceId = "conference-demo";
ConferenceEventListener conferenceEventListener = DefaultConferenceEventListener();
ConferenceRequest conferenceRequest = new ConferenceRequest(getApplicationContext(), conferenceId, token, conferenceEventListener);
Conference conference = InfobipRTC.joinConference(conferenceRequest);

Toast.makeText(getApplicationContext(), String.format("Number of users in the conference is: %d", conference.users().size()), Toast.LENGTH_LONG).show();
```
