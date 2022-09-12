- [`void onJoined(JoinedEvent joinedEvent)`](#on-joined)
- [`void onLeft(LeftEvent leftEvent)`](#on-left)
- [`void onUserJoined(UserJoinedEvent userJoinedEvent)`](#on-user-joined)
- [`void onUserLeft(UserLeftEvent userLeftEvent)`](#on-user-left)
- [`void onUserMuted(UserMutedEvent userMutedEvent)`](#on-user-muted)
- [`void onUserUnmuted(UserUnmutedEvent userUnmutedEvent)`](#on-user-unmuted)
- [`void onError(ErrorEvent errorEvent)`](#on-error)

<a name="on-joined"></a>

## `onJoined(joinedEvent)`

### Description

Method executed when user joins the conference room.

### Arguments

- `joinedEvent`: [`JoinedEvent`](./JoinedEvent) - Instance of the `JoinedEvent`.

### Returns

- `none`

### Example

```java
conference.setEventListener(new DefaultConferenceEventListener() { 
    @Override
    public void onJoined(JoinedEvent joinedEvent) {
        Toast.makeText(getApplicationContext(), String.format("You have joined the conference room. Number of users is: %d",
        joinedEvent.getUsers().size()), Toast.LENGTH_LONG).show();
    }
});
```

<a name="on-left"></a>

## `onLeft(leftEvent)`

### Description

Method executed when user leaves the conference room.

### Arguments

- `leftEvent`: [`LeftEvent`](./LeftEvent)  - Instance of the `LeftEvent`.

### Returns

- `none`

### Example

```java
conference.setEventListener(new DefaultConferenceEventListener() { 
    @Override
    public void onLeft(LeftEvent leftEvent) {
        Toast.makeText(getApplicationContext(), String.format("You have left the conference. Status: %s", leftEvent.getErrorCode().getName()),
        Toast.LENGTH_LONG).show();
    }
});
```

<a name="on-user-joined"></a>

## `onUserJoined(userJoinedEvent)`

### Description

Method executed when another user joins the conference room.

### Arguments

- `userJoinedEvent`: [`UserJoinedEvent`](./UserJoinedEvent) - Instance of the `UserJoinedEvent`.

### Returns

- `none`

### Example

```java
conference.setEventListener(new DefaultConferenceEventListener() { 
    @Override
    public void onUserJoined(UserJoinedEvent userJoinedEvent) {    
        Toast.makeText(getApplicationContext(), String.format("%s joined the conference.", userJoinedEvent.getUser().getIdentity()), Toast.LENGTH_LONG).show();
    }
});
```

<a name="on-user-left"></a>

## `onUserLeft(userLeftEvent)`

### Description

Method executed when another user leaves the conference room.

### Arguments

- `userLeftEvent`: [`UserLeftEvent`](./UserLeftEvent) - Instance of the `UserLeftEvent`.

### Returns

- `none`

### Example

```java
conference.setEventListener(new DefaultConferenceEventListener() { 
    @Override
    public void onUserLeft(UserLeftEvent userLeftEvent) {
        Toast.makeText(getApplicationContext(), String.format("%s left the conference.", userLeftEvent.getUser().getIdentity()), Toast.LENGTH_LONG).show();
    }
});
```

<a name="on-user-muted"></a>

## `onUserMuted(userMutedEvent)`

### Description

Method executed when another user mutes their audio.

### Arguments

- `userMutedEvent`: [`UserMutedEvent`](./UserMutedEvent) - Instance of the `UserMutedEvent`.

### Returns

- `none`

### Example

```java
conference.setEventListener(new DefaultConferenceEventListener() { 
    @Override
    public void onUserMuted(UserMutedEvent userMutedEvent) {
        Toast.makeText(getApplicationContext(), String.format("%s muted their audio.", userMutedEvent.getUser().getIdentity()), Toast.LENGTH_LONG).show();
    }
});
```

<a name="on-user-unmuted"></a>

## `onUserUnmuted(userUnmutedEvent)`

### Description

Method executed when another user unmutes their audio.

### Arguments

- `userUnmutedEvent`: [`UserUnmutedEvent`](./UserUnmutedEvent) - Instance of the `UserUnmutedEvent`.

### Returns

- `none`

### Example

```java
conference.setEventListener(new DefaultConferenceEventListener() { 
    @Override
    public void onUserUnmuted(UserUnmutedEvent userUnmutedEvent) {
        Toast.makeText(getApplicationContext(), String.format("%s unmuted their audio.", userUnmutedEvent.getUser().getIdentity()), Toast.LENGTH_LONG).show();
    }
});
```

<a name="on-error"></a>

## `onError(errorEvent)`

### Description

Method executed when some action during the conference call fails with an error.

### Arguments

- `errorEvent`: [`ErrorEvent`](./ErrorEvent) - Instance of the `ErrorEvent`.

### Returns

- `none`

### Example

```java
conference.setEventListener(new DefaultConferenceEventListener() { 
    @Override
    public void onError(ErrorEvent errorEvent) {
        Toast.makeText(getApplicationContext(), String.format("Conference error: %s.", errorEvent.getErrorCode().getDescription()), Toast.LENGTH_LONG).show();
    }
});
```
