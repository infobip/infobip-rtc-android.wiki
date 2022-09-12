- [`String getIdentity()`](#get-identity)
- [`String getDisplayName()`](#get-display-name)

<a name="get-identity"></a>

## `getIdentity()`

### Description

Getter for the `identity` field.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Value of the `identity` field representing the
  identity of user (source or destination).

### Example

```java
Call call = InfobipRTC.getActiveCall();
User source = call.source();
String identity = source.getIdentity();
```

<a name="get-display-name"></a>

## `getDisplayName()`

### Description

Getter for the `displayName` field.

### Arguments

- `none`

### Returns

- [`String`](https://developer.android.com/reference/java/lang/String) - Value of the `displayName` field representing
  what should be displayed on the device at the call receiving end.

### Example

```java
Call call = InfobipRTC.getActiveCall();
User source = call.source();
String displayName = source.getDisplayName();
```
