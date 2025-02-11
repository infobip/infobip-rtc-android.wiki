This tutorial demonstrates how to integrate Infobip RTC screen sharing
functionality into your Android application.

Starting from Android 14, screen share should be started as
a [foreground service](https://developer.android.com/about/versions/14/changes/fgs-types-required#media-projection).

Firstly, create a new class that extends Android [
`Service`](https://developer.android.com/reference/android/app/Service).
This class will ensure that screen share is started when all the requirements are met.

```java
public class ScreenShareService extends Service {
    @Override
    public void onCreate() {
        super.onCreate();
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            createNotificationChannel();
        }
    }

    @Nullable
    @Override
    public IBinder onBind(Intent intent) {
        return null;
    }

    @Override
    public int onStartCommand(Intent intent, int flags, int startId) {
        int resultCode = intent.getIntExtra("resultCode", Activity.RESULT_CANCELED);
        Intent data = intent.getParcelableExtra("data");

        startForegroundService();
        startScreenShare(resultCode, data);

        return START_NOT_STICKY;
    }

    private void startForegroundService() {
        Notification notification = createNotification();
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
            startForeground(NOTIFICATION_ID, notification, ServiceInfo.FOREGROUND_SERVICE_TYPE_MEDIA_PROJECTION);
        } else {
            startForeground(NOTIFICATION_ID, notification);
        }
    }

    private void startScreenShare(int resultCode, Intent data) {
        try {
            ScreenCapturer screenCapturer = new ScreenCapturer(resultCode, data);
            ApplicationCall applicationCall = InfobipRTC.getInstance().getActiveApplicationCall();
            if (applicationCall != null) {
                applicationCall.startScreenShare(screenCapturer);
            }
        } catch (ActionFailedException e) {
            Log.e("ScreenShareService", "Failed to start screen share", e);
        }
    }

    private void createNotificationChannel() {
        // Code omitted for brevity
    }

    private Notification createNotification() {
        // Code omitted for brevity
    }
}
```

Next, add the permissions: [
`FOREGROUND_SERVICE`](https://developer.android.com/reference/android/Manifest.permission#FOREGROUND_SERVICE) and [
`FOREGROUND_SERVICE_MEDIA_PROJECTION`](https://developer.android.com/reference/android/Manifest.permission#FOREGROUND_SERVICE_MEDIA_PROJECTION)
under the `<manifest>` tag in your `AndroidManifest.xml` file:

```xml
<manifest>
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE"/>
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PROJECTION"/>
    ...
</manifest>
```

Then, add the following service definition under the `<application>` tag in your `AndroidManifest.xml` file, ensuring
that `android:foregroundServiceType` property is set to `mediaProjection`.

```xml
<application>
    <service
            android:name=".service.ScreenShareService"
            android:enabled="true"
            android:exported="false"
            android:foregroundServiceType="mediaProjection"
    />
    ...
</application>
```

In the `MainActivity`, implement the logic to trigger the screen sharing prompt using the [
`MediaProjectionManager`](https://developer.android.com/reference/android/media/projection/MediaProjectionManager). This
involves capturing the user's consent to share their screen and passing the result to the `ScreenShareService`.

```java
public class MainActivity extends AppCompatActivity implements ApplicationCallEventListener {
    private static final int SCREEN_SHARE_REQUEST_CODE = 100;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        Button startScreenShareButton = findViewById(R.id.startScreenShareButton);
        startScreenShareButton.setOnClickListener(v -> {
            MediaProjectionManager mediaProjectionManager = (MediaProjectionManager) getSystemService(Context.MEDIA_PROJECTION_SERVICE);
            startActivityForResult(mediaProjectionManager.createScreenCaptureIntent(), SCREEN_SHARE_REQUEST_CODE);
        });
    }

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode == SCREEN_SHARE_REQUEST_CODE) {
            Intent screenShareServiceIntent = new Intent(this, ScreenShareService.class);
            screenShareServiceIntent.putExtra("resultCode", resultCode);
            screenShareServiceIntent.putExtra("data", data);
            startService(screenShareServiceIntent);
        }
    }
}
```

Finally, to display the shared content, subscribe to the [
`onScreenShareAdded(ScreenShareAddedEvent)`](./ApplicationCallEventListener#on-screen-share-added) method. This method
provides access to the screen share track, which can be rendered using a
[`VideoRenderer`](./VideoRenderer).

```java
public class MainActivity extends AppCompatActivity implements ApplicationCallEventListener {
    // Code omitted for brevity
    @Override
    public void onScreenShareAdded(ScreenShareAddedEvent screenShareAddedEvent) {
        RTCVideoTrack track = screenShareAddedEvent.getTrack();
        VideoRenderer renderer = findViewById(R.id.local_screen_share_renderer);

        if (track != null && renderer != null) {
            initVideoRenderer(renderer);
            track.addSink(renderer);
        }
    }

    private void initVideoRenderer(VideoRenderer renderer) {
        renderer.init();
        renderer.setZOrderMediaOverlay(true);
        renderer.setScalingType(RendererCommon.ScalingType.SCALE_ASPECT_FILL);
    }
}
```
