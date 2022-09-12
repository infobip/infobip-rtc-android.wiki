- [`ConferenceUser getUser()`](#get-user)

<a name="get-user"></a>

## `getUser()`

### Description

Getter for the `user` field.

### Arguments

- `none`

### Returns

- [`ConferenceUser`](./ConferenceUser) - Value of the `user` field representing the user who left the conference room.

### Example

```java
DefaultConferenceEventListener conferenceEventListener = new DefaultConferenceEventListener() {
    @Override
    public void onUserLeft(UserLeftEvent userLeftEvent) {
        Log.d("WebRTC", String.format("%s left the conference.", userLeftEvent.getUser().getIdentity()));
    }
};
```
