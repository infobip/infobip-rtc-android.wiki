- [` static void updatePushRegistration(Context context, String newToken)`](#update-push-registration)

\
\
<a name="update-push-registration"></a>

## `updatePushRegistration(context, newToken)`

### Description

Update device token used for receiving push notifications from Infobip's SDK.

### Arguments

- `context`: [`Context`](https://developer.android.com/reference/android/content/Context) - An instance of the
  `android.content.Context` class, which provides access to system services, resources, and application-specific data in
  an Android application.
- `newToken`: [`String`](https://developer.android.com/reference/java/lang/String) - The new FCM token for the device.

### Returns

- `N/A`

### Example

```java
class FcmService extends FirebaseMessagingService {

    @Override
    public void onNewToken(String token) {
        // Forward the new FCM token to Infobip's SDK
        PushRegistrationService.updatePushRegistration(getApplicationContext(), token);
        // Additional handling of the token, if necessary
    }
}
```
