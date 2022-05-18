- [`List<User> getUsers()`](#getUsers)

<a name="getUsers"></a>

## `List<User> getUsers()`

### Description

Getter for the `users` field.

### Arguments

- `none`

### Returns

- `List<ConferenceUser>`: [`List<ConferenceUser>`](./ConferenceUser) - Value of the `users` field representing a list of
  users who joined the conference room.

### Example

```java
DefaultConferenceEventListener conferenceEventListener = new DefaultConferenceEventListener() {
    @Override
    public void onJoined(JoinedEvent joinedEvent) {
        Log.d("WebRTC", String.format("Number of users in the conference is: %d", joinedEvent.getUsers().size()));
    }
};
```
