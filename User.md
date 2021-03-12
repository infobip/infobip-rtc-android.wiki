* [`User(String identity, String displayName)`](#constructor)
* [`User(String identity, String displayName, boolean muted)`](#User)
* [`String getIdentity()`](./User.md/getIdentity)
* [`String getDisplayName()`](#getDisplayName)
* [`boolean isMuted()`](#isMuted)

<a name="constructor"></a>
## `User(identity, displayName)`

### Description
Creates a new instance using given parameters.

### Arguments
* `identity`: [*String*](https://developer.android.com/reference/java/lang/String) - Representing identity of the registered user.
* `displayName`: [*String*](https://developer.android.com/reference/java/lang/String) - Representing what should be displayed on a device.

### Returns
[`User`](./User.md) - Created instance.

### Example
```
String identity = obtainIdentity();
String displayName = obtainDisplayName();

User user = new User(identity, displayName);
Log.d("WebRTC", "User with identity: " + user.getIdentity() + " and displayName: " + user.getDisplayName());
```

<a name="User"></a>
## `User(identity, displayName, muted)`

### Description
Creates a new instance using given parameters.

### Arguments
* `identity`: [*String*](https://developer.android.com/reference/java/lang/String) - Representing identity of the registered user.
* `displayName`: [*String*](https://developer.android.com/reference/java/lang/String) - Representing what should be displayed on a device.
* `muted`: [*boolean*](https://developer.android.com/reference/java/lang/Boolean) - Representing if user is muted or not.

### Returns
[`User`](./User.md) - Created instance.

### Example
```
String identity = obtainIdentity();
String displayName = obtainDisplayName();
boolean muted = false; 

User user = new User(identity, displayName, muted);
Log.d("WebRTC", "User with identity: " + user.getIdentity() + " and displayName: " + user.getDisplayName() + " and muted: " + user.isMuted());
```

<a name="getIdentity"></a>
## `getIdentity()`

### Description
Getter for `identity` field.

### Arguments
none

### Returns
[`String`](https://developer.android.com/reference/java/lang/String) - Value of `identity` field.

### Example
```
String identity = obtainIdentity();
String displayName = obtainDisplayName();

User user = new User(identity, displayName);
Log.d("WebRTC", "User with identity: " + user.getIdentity());
```

<a name="getDisplayName"></a>
## `getDisplayName()`

### Description
Getter for `displayName` field.

### Arguments
none

### Returns
[`String`](https://developer.android.com/reference/java/lang/String) - Value of `displayName` field.

### Example
```
String identity = obtainIdentity();
String displayName = obtainDisplayName();

User user = new User(identity, displayName);
Log.d("WebRTC", "User with displayName: " + user.getDisplayName());
```

<a name="isMuted"></a>
## `isMuted()`

### Description
Getter for `muted` field.

### Arguments
none

### Returns
[`boolean`](https://developer.android.com/reference/java/lang/Boolean) - true if the user's audio is muted, otherwise false.


### Example
```
String identity = obtainIdentity();
String displayName = obtainDisplayName();
boolean muted = false; 

User user = new User(identity, displayName, muted);
Log.d("WebRTC", user.isMuted() ? "User is muted." : "User is not muted.");
```
