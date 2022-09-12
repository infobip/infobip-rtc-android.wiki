- [`ConferenceUser getUser()`](#get-user)

<a name="get-user"></a>

## `getUser()`

### Description

Getter for the `user` field.

### Arguments

- `none`

### Returns

- [`ConferenceUser`](./ConferenceUser) - Value of the `user` field representing the user who muted their audio.

### Example

```java
DefaultConferenceEventListener conferenceEventListener = new DefaultConferenceEventListener() {
    @Override
    public void onUserMuted(UserMutedEvent userMutedEvent) {
        Log.d("WebRTC", String.format("%s muted their audio.", userMutedEvent.getUser().getIdentity()));
    }
};
```
