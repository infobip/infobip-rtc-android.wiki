- [`String getIdentity()`](#get-identity)
- [`String getDisplayName()`](#get-display-name)
- [`boolean isMuted()`](#is-muted)

<a name="get-identity"></a>

## `getIdentity()`

### Description

Getter for the `identity` field.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Value of the `identity` field representing the
  identity of the conference room participant.

### Example

```java
Conference conference = InfobipRTC.getActiveConference();
List<ConferenceUser> conferenceUsers = conference.users();
ConferenceUser conferenceUser = conferenceUsers.get(0);
String identity = conferenceUser.getIdentity();
```

<a name="get-display-name"></a>

## `getDisplayName()`

### Description

Getter for the `displayName` field.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Value of the `displayName` field representing
  what should be displayed on other conference room participants devices.

### Example

```java
Conference conference = InfobipRTC.getActiveConference();
List<ConferenceUser> conferenceUsers = conference.users();
ConferenceUser conferenceUser = conferenceUsers.get(0);
String displayName = conferenceUser.getDisplayName();
```

<a name="is-muted"></a>

## `isMuted()`

### Description

Getter for the `muted` field.

### Arguments

- `none`

### Returns

- [`boolean`](https://developer.android.com/reference/java/lang/Boolean) - `true` if user's audio is muted,
  otherwise `false`.

### Example

```java
Conference conference = InfobipRTC.getActiveConference();
List<ConferenceUser> conferenceUsers = conference.users();
ConferenceUser conferenceUser = conferenceUsers.get(0);
boolean isMuted = conferenceUser.isMuted();
```
