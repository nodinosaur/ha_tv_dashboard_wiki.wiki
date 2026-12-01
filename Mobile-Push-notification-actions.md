## 🔘 Notification buttons and click to open

_From version 2026.12.0 (156)._

A notification on the TV can have buttons, as actionable notifications on a phone do. Press one with the remote and Home Assistant gets the same event a phone sends, so one automation works on both. A notification can also open a camera or a dashboard in the app when you press OK on it.

In the examples, replace `notify.mobile_app_<tv>` with your TV's notify action (**Developer tools → Actions**, type `notify.mobile_app_`).

### Buttons

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/notification-buttons.jpg" alt="A Garage notification with two buttons, Close it and Leave it" width="420">
</p>

Add up to three buttons with `actions`. Each needs an `action` (the name your automation waits for) and a `title` (the text on the button).

```yaml
action: notify.mobile_app_<tv>
data:
  title: Front gate
  message: Someone is at the gate
  data:
    notif_type: info
    tag: front-gate
    actions:
      - action: OPEN_GATE
        title: Open gate
      - action: IGNORE
        title: Ignore
```

Buttons work on these notification types:
- `info`, and `alert`, `status` and `warning`, which look the same
- `image`
- camera notifications (`notif_type: stream`, or no `notif_type`)

Notifications sent over MQTT can't have buttons.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/notification-camera-buttons.jpg" alt="A camera notification with Unlock and Ignore buttons" width="420">
</p>

**What you see on the TV:**
- While a notification with buttons is showing, **it has the remote**. The first button is selected; OK presses it. The remote doesn't reach the app you're watching until the notification closes.
- **Pressing a button closes the notification.**
- **Back closes it** without pressing anything, and so does its timer (`duration`). The remote goes back to what you were watching.
- If two notifications with buttons are showing, the newest one has the remote.
- A notification without buttons never takes the remote, as before.

**Not supported yet:** reply buttons (`action: REPLY` or `behavior: textInput`) and link buttons (`action: URI`). They're left out, and the rest of the buttons still show.

### Waiting for a button in an automation

A button press fires the `mobile_app_notification_action` event, with the button's `action`, the notification's `tag`, `title` and `message`, and the other fields you sent in `data`. Use a `tag` so your automation only reacts to its own notification.

```yaml
alias: Gate camera, open from the TV
triggers:
  - trigger: state
    entity_id: binary_sensor.gate_motion
    to: "on"
actions:
  - action: notify.mobile_app_<tv>
    data:
      title: Front gate
      message: Someone is at the gate
      data:
        tag: front-gate
        entity_id: camera.gate
        video: hls
        config:
          duration: 30
        actions:
          - action: OPEN_GATE
            title: Open gate
          - action: IGNORE
            title: Ignore
  - wait_for_trigger:
      - trigger: event
        event_type: mobile_app_notification_action
        event_data:
          action: OPEN_GATE
          tag: front-gate
    timeout: "00:00:30"
    continue_on_timeout: false
  - action: cover.open_cover
    target:
      entity_id: cover.front_gate
mode: single
```

You can check what the TV sends in Home Assistant: **Developer tools → Events**, listen to `mobile_app_notification_action`, then press a button on the TV.

**When a notification with buttons is closed without a press**, by Back or its timer, the TV fires `mobile_app_notification_cleared` with the same fields, without `action`. Notifications without buttons send nothing.

> [!NOTE]
> The companion app on a phone sends every value as text. The TV sends nested values such as `config` as they were sent. Matching on `action` or `tag` works the same on both.

### Click to open: `clickAction`

Add `clickAction` to make OK on the notification open something in HA TV Dashboard, then close the notification.

| `clickAction` | Opens |
| :------------ | :---- |
| `entityId:camera.front_door` | That camera, in the app's Cameras screen |
| `/lovelace/cameras` | That Home Assistant page in the app's Dashboard tab. One or two parts, like a [link to the app](Open-the-app-from-Home-Assistant) |

```yaml
action: notify.mobile_app_<tv>
data:
  title: Front door
  message: Someone is at the door
  data:
    notif_type: stream
    video: hls
    entity_id: camera.front_door
    clickAction: "entityId:camera.front_door"
    config:
      duration: 20
```

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/notification-click-to-open.jpg" alt="A camera notification with a white focus ring: Press OK to open the camera" width="420"><br>
  <em>The white ring shows that <kbd>OK</kbd> opens the camera</em>
</p>

It works on camera, `info` and `image` notifications. A notification with a `clickAction` takes the remote while it shows, like one with buttons: OK opens the target, Back or the timer just close it.

- **With buttons too:** the first button is selected. Press Up to reach the picture or video, then OK to open.
- **A camera notification with buttons and no `clickAction`:** Up then OK on the video opens that camera.
- **Any other value** (a full web address, `app://…`, `noAction` and so on) is ignored, and the notification behaves as if it had no `clickAction`.

Opening sends nothing to Home Assistant.

### See also

- [Notification commands](Mobile-Push-notification-commands), including `clear_notification` to close a notification by its `tag`
- [Camera sound](Camera-sound), for sound in a camera notification
- [Mobile Push notification config](Mobile-Push-notification-config)
