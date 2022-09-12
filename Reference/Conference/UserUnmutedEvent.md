- [`ConferenceUser getUser()`](#get-user)

<a name="get-user"></a>

## `getUser()`

### Description

Getter for the `user` field.

### Arguments

- `none`

### Returns

- [`ConferenceUser`](./ConferenceUser) - Value of the `user` field representing the user who unmuted their audio.

### Example

```java
DefaultConferenceEventListener conferenceEventListener = new DefaultConferenceEventListener() {
    @Override
    public void onUserUnmuted(UserUnmutedEvent userUnmutedEvent) {
        Log.d("WebRTC", String.format("%s unmuted their audio.", userUnmutedEvent.getUser().getIdentity()));
    }
};
```
