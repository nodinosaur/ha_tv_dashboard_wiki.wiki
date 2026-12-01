## 🔗 Open the app from Home Assistant

_From version 2026.12.0 (156)._

Home Assistant can open HA TV Dashboard on your TV, and choose what it
shows: a dashboard, the Cameras screen, one camera, or the notification history. It works on both
editions (full and lite).

### The links

| Link | Opens |
|---|---|
| `hatvdash://open` | The app |
| `hatvdash://dashboard` | The Dashboard tab, on your chosen dashboard |
| `hatvdash://dashboard/tv-dashboard/home` | The Home Assistant dashboard at `tv-dashboard/home` |
| `hatvdash://cameras` | The Cameras tab |
| `hatvdash://cameras/camera.front_door` | That camera, full screen |
| `hatvdash://notifications` | The notification history |
| `hatvdash://homecontrol` | The HomeControl panel, over whatever you're watching |

**Any dashboard works by its path,** the part of its address after the port: for
`http://homeassistant.local:8123/tv-dashboard/home`, the link is `hatvdash://dashboard/tv-dashboard/home`.

- **A dashboard saved in Settings → Dashboard** becomes the app's chosen dashboard, as choosing it
  there does, and opens with the address you saved (`?kiosk` included).
- **Any other dashboard** opens once, in kiosk mode (no Home Assistant header or sidebar). The app
  goes back to your chosen dashboard when it restarts, when you choose one in Settings, or when it
  gets `hatvdash://dashboard`.

A path can be one or two parts of letters, digits, `-` and `_`.

**`hatvdash://homecontrol` opens the HomeControl panel over whatever is playing,** without bringing
the app to the front: a way to open it from a launcher button (tvQuickActions, for example) or an
automation when your remote's buttons can't be captured, such as a TV remote over HDMI-CEC. It needs
HomeControl's accessibility service on (Settings → Permissions → Home Control), but no trigger button. With the
service off, the app opens and explains how to turn it on.

Links do nothing until the app is signed in to Home Assistant, except `hatvdash://homecontrol`,
which opens the panel whenever its service is on, as its remote button does.

### With the Android TV Remote integration

Use `remote.turn_on` with the link as the `activity`:

```yaml
action: remote.turn_on
target:
  entity_id: remote.living_room_tv
data:
  activity: hatvdash://dashboard/tv-dashboard/home
```

The app's package name (`io.homeassistant.companion.androidtv`) doesn't work as the `activity`:
the integration opens package names through the Google Play Store, which no longer works for many
apps. Use a `hatvdash://` link instead.

#### Turn the TV on and open a dashboard

```yaml
sequence:
  - action: remote.turn_on
    target:
      entity_id: remote.living_room_tv
  - delay: "00:00:05"
  - action: remote.turn_on
    target:
      entity_id: remote.living_room_tv
    data:
      activity: hatvdash://dashboard/tv-dashboard/home
```

#### Show a camera when someone rings the doorbell

```yaml
triggers:
  - trigger: state
    entity_id: binary_sensor.doorbell
    to: "on"
actions:
  - action: remote.turn_on
    target:
      entity_id: remote.living_room_tv
    data:
      activity: hatvdash://cameras/camera.front_door
```

### With the Android Debug Bridge integration, or ADB

```yaml
action: androidtv.adb_command
target:
  entity_id: media_player.living_room_tv
data:
  command: am start -a android.intent.action.VIEW -d hatvdash://cameras
```

From a computer: `adb shell am start -a android.intent.action.VIEW -d hatvdash://cameras`

### Other ways

- **Settings → Help** on the TV lists these links, with your own dashboards filled in.
- The [`command_webview` notification command](Mobile-Push-notification-commands#command_webview-open-a-dashboard) also opens a dashboard, with no Android TV Remote integration or ADB needed.

### See also

- [Notification commands](Mobile-Push-notification-commands)
- [Remote control and mouse](Remote-control-and-mouse)
