- [`ConferenceUser getUser()`](#get-user)

<a name="get-user"></a>

## `getUser()`

### Description

Getter for the `user` field.

### Arguments

- `none`

### Returns

- [`ConferenceUser`](./ConferenceUser) - Value of the `user` field representing the user who joined the conference room.

### Example

```java
DefaultConferenceEventListener conferenceEventListener = new DefaultConferenceEventListener() {
    @Override
    public void onUserJoined(UserJoinedEvent userJoinedEvent) {
        Log.d("WebRTC", String.format("%s joined the conference.", userJoinedEvent.getUser().getIdentity()));
    }
};
```
