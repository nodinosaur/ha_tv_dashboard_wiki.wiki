## 🪟 Allow overlays: "Display over other apps"

Notifications, camera pop-ups and [Home Control](Home-Control) appear **on top of** whatever you're watching. Android calls that **Display over other apps** (or _Draw over other apps_), and you have to allow it once.

The app uses it only to draw its own notifications and panels. It doesn't read or capture anything from other apps.

It's also needed by the [notification commands](Mobile-Push-notification-commands) that open an app or a dashboard.

### Check it on the TV

Open **Settings → Permissions → Overlay**.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/settings-permissions-overlay.jpg" alt="Settings → Permissions → Overlay: Overlays are on" width="760">
</p>

✅ **Overlays are on**: you're done.

If it's off, select it. Android opens its own **Allow display over other apps** screen: turn on **HA TV Dashboard**, then press <kbd>Back</kbd>. On a TV without that screen, the app shows the ADB steps below instead.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/setup-overlay-03.png" alt="Android's Allow display over other apps screen" width="560">
</p>

### No such screen on your TV? Use ADB

Some TVs, such as the **NVIDIA Shield**, don't have the Android screen. On those, turn it on once from a computer with [ADB](https://developer.android.com/tools/adb):

1. On the TV, turn on **Developer options** and **USB debugging** (or **Network debugging**). The steps differ by TV: usually you press **Build** seven times in **Settings → Device Preferences → About**.
2. On your computer, connect to the TV and allow the computer on the TV when it asks:

```bash
adb connect 192.168.1.50   # your TV's IP address
```

3. Allow the overlay:

```bash
adb shell appops set io.homeassistant.companion.androidtv SYSTEM_ALERT_WINDOW allow
```

4. Check **Settings → Permissions → Overlay** again: it now says **Overlays are on**.

> [!NOTE]
> On some TVs the permission is lost after a restart. The app then shows an Android notification, **Permission required**: select it to turn the permission back on.

### Next: [add your dashboard →](HA-TV-Dashboard-configure-dashboard)
