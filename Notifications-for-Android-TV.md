## 📦 Moving from "Notifications for Android TV"

> [!IMPORTANT]
> **Version 2026.10.0 removed support for the [Notifications for Android TV / Fire TV](https://www.home-assistant.io/integrations/nfandroidtv) integration**, and the app's built-in notification server with it. Notifications now come only through Home Assistant's **Mobile App** integration, which does more: buttons, commands, camera sound, and no server to keep running on the TV.

If you still have automations using `notify.<your_tv>` from that integration, here's how to move them over. You can then delete the Notifications for Android TV integration from Home Assistant.

### 1️⃣ Find the new notify action

When the app signed in, it got its own: **`notify.mobile_app_<tv>`**. See [Your first notification](Mobile-Push-notification-config).

### 2️⃣ Move the settings

| Notifications for Android TV | Mobile App |
| :--- | :--- |
| `action: notify.lounge_tv` | `action: notify.mobile_app_lounge_tv` |
| `data:` → `duration`, `position`, `fontsize`, `color`, `transparency` | `data:` → `data:` → **`config:`** → the same names. `transparency` is a number: `5` solid, `3` half ([all values](Mobile-Push-notification-config#reference-config)) |
| `image:` → `url:` | `image:` with the address |
| `image:` → `path:` (a file on the server) | Move the file into `/config/www`, then `image: http://<server>:8123/local/<file>` |
| `icon:` → `url:` or `path:` | `icon:`, the same way as `image` |
| The JSON in `message` (`entity_id`, `camera_name`, `video`, `filter`) | Ordinary keys under `data:`, and `message` is just the text |
| `interrupt` | Not needed. A notification with [buttons](Mobile-Push-notification-actions) takes the remote by itself |

### Before and after

<table>
<tr><th>Before: Notifications for Android TV</th><th>After: Mobile App</th></tr>
<tr><td>

```yaml
action: notify.lounge_tv
data:
  title: Front door
  message: |
    '{
      "message":"Person detected",
      "filter":"person",
      "entity_id":"camera.front_door",
      "camera_name":"Front Door",
      "video":"hls"
    }'
  data:
    fontsize: large
    position: center
    duration: 5
    transparency: 50%
    color: red
    icon:
      path: /config/www/nest/nest_doorbell_150px.png
```

</td><td>

```yaml
action: notify.mobile_app_lounge_tv
data:
  title: Front door
  message: Person detected
  data:
    filter: person
    entity_id: camera.front_door
    camera_name: Front Door
    video: hls
    icon: http://192.168.1.10:8123/local/nest/nest_doorbell_150px.png
    config:
      fontsize: large
      position: center
      duration: 5
      transparency: 3
      color: red
```

</td></tr>
</table>

### Next

- 🖼️ [Notification types](Mobile-Push-notification-types): everything the TV can show
- 🚪 [Nest doorbell on the TV](Mobile-Push-notification-Detect-person): the doorbell automations, rewritten for the Mobile App
