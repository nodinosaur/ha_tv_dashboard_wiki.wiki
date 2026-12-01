### Configure app to show notification overlays

Draw over other apps permission: Permission is required to create an overlay.

From version 2026.12.0, the [notification commands](Mobile-Push-notification-commands) that open an app or a dashboard need it too.

⚠️ IMPORTANT NOTICE ⚠️:

Depending on the Android version and manufacturer this option may not be available in the system setting menu. In this case, you will have to enable it via an ADB command. After enabling `USB debugging` on your AndroidTV, you can send the command using a computer or other device that can send ADB commands. 

The ADB command is:
```
adb shell appops set io.homeassistant.companion.androidtv SYSTEM_ALERT_WINDOW allow
```

List of known devices affected:
- Nvidia Shield



### Otherwise


Navigate to settings.

![Step one](images/setup-overlay-01.png)

In `Set up` select `Enable`.

![Step two](images/setup-overlay-02.png)

Toggle `HA TV Dashboard` to on.

![Step three](images/setup-overlay-03.png)

Navigate back.

![Step four](images/setup-overlay-04.png)
