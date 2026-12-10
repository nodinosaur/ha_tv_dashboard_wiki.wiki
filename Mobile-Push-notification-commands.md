## 🎬 Notification commands

_From version 2026.12.0 (156)._

A notification command makes the TV do something: open an app, pause what's playing, set the volume, open a dashboard, close a notification, or send its sensors to Home Assistant. Nothing is shown on the TV.

The commands use the same `message` values and `data` keys as the official Home Assistant companion app (see its [Notification Commands](https://companion.home-assistant.io/docs/notifications/notification-commands) page), so one automation can drive a phone and the TV.

In every example below, replace `notify.mobile_app_<tv>` with your TV's notify action. You'll find it in Home Assistant under **Developer tools → Actions**: type `notify.mobile_app_` and pick your TV.

### Before you start

- **Commands only work through the Mobile App push channel**, the `notify.mobile_app_<tv>` action. They don't work over MQTT.
- **A command shows nothing on the TV.** It just happens.
- **A command with missing or wrong data** is treated as an ordinary notification. It only shows on the TV if it also has `notif_type` or `config`. Adding `notif_type: info` while you test is a handy way to see when a command was refused.
- **Open an app and open a dashboard need "Display over other apps".** See [Configure Overlay Permission](HA-TV-Dashboard-configure-overlay). Without it the TV opens the permission screen once (until the app restarts) and starts nothing.
- **Media control needs Notification access.** See [Notification access for media control](#notification-access-for-media-control) below.

| `message` | What it does | `data` |
| :-------- | :----------- | :----- |
| `command_launch_app` | Opens an app | `package_name` |
| `command_media` | Play, pause, skip and so on in an app | `media_command`, `media_package_name` |
| `command_volume_level` | Sets the volume | `media_stream`, `command` |
| `command_webview` | Opens a dashboard in HA TV Dashboard | `command` (optional) |
| `clear_notification` | Closes a notification that is showing | `tag` |
| `command_update_sensors` | Sends the TV's sensors to Home Assistant now | none |

---

### `command_launch_app`: open an app

Opens the app with this package name. If the app isn't installed, its Play Store page opens instead.

| Param | Values | Optional |
| :---- | :----- | :------- |
| `package_name` | The app's package name, for example `com.google.android.youtube.tv` for YouTube | ✗ |

To find an app's package name, open its page on [Google Play](https://play.google.com) in a browser: it's the part after `id=` in the address.

```yaml
alias: Open YouTube on the TV
triggers:
  - trigger: state
    entity_id: input_button.tv_youtube
actions:
  - action: notify.mobile_app_<tv>
    data:
      message: command_launch_app
      data:
        package_name: com.google.android.youtube.tv
mode: single
```

Needs "Display over other apps".

---

### `command_media`: control what's playing

Sends a play, pause or skip to an app that is playing something.

| Param | Values | Optional |
| :---- | :----- | :------- |
| `media_command` | `play`, `pause`, `play_pause`, `stop`, `next`, `previous`, `fast_forward`, `rewind` | ✗ |
| `media_package_name` | The package name of the app that is playing, for example `com.google.android.youtube.tv` | ✗ |

If that app isn't playing anything, the command is treated as an ordinary notification (see [Before you start](#before-you-start)).

```yaml
alias: Pause YouTube when the doorbell rings
triggers:
  - trigger: state
    entity_id: binary_sensor.doorbell
    to: "on"
actions:
  - action: notify.mobile_app_<tv>
    data:
      message: command_media
      data:
        media_command: pause
        media_package_name: com.google.android.youtube.tv
mode: single
```

#### Notification access for media control

Android only lets an app control another app's playback if it has **Notification access**. HA TV Dashboard doesn't read your notifications; Android simply ties the two together.

**On a TV that has the screen:** on the TV, open **Settings → Apps → Special app access → Notification access**, and turn on `HA TV Dashboard`. The menu names can differ a little between TVs. The first time you send `command_media` without access, the app tries to open this screen for you.

**On a TV without the screen**, such as the NVIDIA Shield on Android 11 (checked 2026-12-01), the only way to turn it on is with an ADB command. Turn on `USB debugging` (see [Developer mode](Developer-mode)), connect from a computer, then run:

```
adb shell cmd notification allow_listener io.homeassistant.companion.androidtv/io.homeassistant.companion.androidtv.module.notification.framework.commands.MediaControlListenerService
```

You only need to do this once.

---

### `command_volume_level`: set the volume

Sets one of the TV's volumes to a level, and shows the TV's volume bar.

| Param | Values | Optional |
| :---- | :----- | :------- |
| `media_stream` | `music_stream` (what you hear from apps and films), `alarm_stream`, `notification_stream`, `system_stream`, `ring_stream`, `call_stream` | ✗ |
| `command` | The level, a whole number. A number above the TV's maximum sets the maximum | ✗ |

```yaml
alias: Turn the TV down at bedtime
triggers:
  - trigger: time
    at: "22:00:00"
actions:
  - action: notify.mobile_app_<tv>
    data:
      message: command_volume_level
      data:
        media_stream: music_stream
        command: 5
mode: single
```

> [!NOTE]
> On a box that sends its sound over HDMI and lets the TV set the volume (HDMI-CEC), such as the NVIDIA Shield, this command changes nothing. That's expected: the box always sends full volume, and the TV's own volume decides. Use your TV's own integration in Home Assistant to change the volume instead.

---

### `command_webview`: open a dashboard

Brings HA TV Dashboard to the front and opens a Home Assistant page in it.

| Param | Values | Optional |
| :---- | :----- | :------- |
| `command` | The page's path, the part of its address after `:8123`, for example `/history` or `/lovelace/cameras`. One or two parts. Leave it out to open your chosen dashboard | ✓ |

A dashboard you saved in **Settings → Dashboard** becomes the chosen one. Any other page opens once; the app goes back to your chosen dashboard when it restarts. The same rules apply to [links that open the app](Open-the-app-from-Home-Assistant).

```yaml
alias: Show the energy dashboard on the TV
triggers:
  - trigger: state
    entity_id: input_button.tv_energy
actions:
  - action: notify.mobile_app_<tv>
    data:
      message: command_webview
      data:
        command: /energy
mode: single
```

To open your chosen dashboard, leave out `data`:

```yaml
action: notify.mobile_app_<tv>
data:
  message: command_webview
```

Needs "Display over other apps".

---

### `clear_notification`: close a notification

Closes any notification on the TV that was sent with the same `tag`. It works for `info`, `image` and camera notifications. If nothing with that tag is showing, nothing happens.

| Param | Values | Optional |
| :---- | :----- | :------- |
| `tag` | The `tag` you gave the notification | ✗ |

Send the notification with a `tag`:

```yaml
action: notify.mobile_app_<tv>
data:
  title: Washing machine
  message: The wash has finished
  data:
    notif_type: info
    tag: washing
    config:
      duration: 600
```

Then close it when it no longer applies:

```yaml
alias: Clear the washing notification when the door opens
triggers:
  - trigger: state
    entity_id: binary_sensor.washing_machine_door
    to: "on"
actions:
  - action: notify.mobile_app_<tv>
    data:
      message: clear_notification
      data:
        tag: washing
mode: single
```

---

### `command_update_sensors`: update the TV's sensors

Sends all of the TV's [sensors](Sensors-in-Home-Assistant) to Home Assistant now, instead of waiting for the next update.

```yaml
alias: Update the TV's sensors when I get home
triggers:
  - trigger: state
    entity_id: person.me
    to: home
actions:
  - action: notify.mobile_app_<tv>
    data:
      message: command_update_sensors
mode: single
```

---

### Not supported

The companion app's other commands, such as `command_activity`, `command_broadcast_intent` and `command_screen_on`, and the phone-only ones (Bluetooth, flashlight, ringer mode and so on), aren't commands on the TV. Sent on their own, they show nothing. With `config` or `notif_type`, the message is shown as an ordinary notification.

### See also

- [Notification buttons and click to open](Mobile-Push-notification-actions)
- [Open the app from Home Assistant](Open-the-app-from-Home-Assistant)
- [Mobile Push notification config](Mobile-Push-notification-config)
