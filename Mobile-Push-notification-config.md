## 🔔 Your first notification

Home Assistant sends notifications to the TV through the **Mobile App** integration, the same way it notifies your phone. When you signed in, the TV got its own notify action, named after the TV: a TV called `Living Room TV` is **`notify.mobile_app_living_room_tv`**.

> [!TIP]
> Not sure of yours? On the TV, **Settings → Help → Notifications** shows it. Or in Home Assistant, open **Developer tools → Actions** and type `notify.mobile_app_`.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/settings-help-notifications.jpg" alt="Settings → Help → Notifications shows this TV's notify action" width="640">
</p>

In the examples on this wiki, replace `notify.mobile_app_<tv>` with yours.

### Send one now

In Home Assistant, open **Developer tools → Actions**, switch to **YAML mode**, paste this and select **Perform action**:

```yaml
action: notify.mobile_app_<tv>
data:
  title: Hello
  message: This came from Home Assistant
```

A card appears at the bottom right of the TV, over whatever is playing, for 5 seconds. That's all a notification needs _(from 2026.12.0)_.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/notification-info-icon.jpg" alt="An info card on the TV" width="340">
</p>

To change how it looks, add `data` and its `config`. Both are optional: anything you leave out keeps its default.

```yaml
action: notify.mobile_app_<tv>
data:
  title: Hello
  message: This came from Home Assistant
  data:
    notif_type: info        # optional: info is what you get anyway
    config:                 # optional: how it looks
      position: top-left
      duration: 8
```

> [!IMPORTANT]
> **Nothing appeared?** Check that [overlays are allowed](HA-TV-Dashboard-configure-overlay). **Before 2026.12.0**, a notification also needed `notif_type` or `config` under the inner `data`, even an empty `config:`. Without either, the TV accepted the message and showed nothing.

> [!NOTE]
> **Sending to a notify group with your phones?** From 2026.12.0 those notifications pop up on the TV too, since a title and message are enough. Send to the TV's own `notify.mobile_app_<tv>` instead, or leave the TV out of the group.
>
> Messages meant only for phones, such as `request_location_update`, `remove_channel` or a phone's own `command_` messages, still show nothing on the TV, unless the notification has `config` or `notif_type`.

### How a notification is built

```yaml
action: notify.mobile_app_<tv>   # 👈 your TV
data:
  title: Front door              # the heading
  message: Someone's at the door # the text
  data:                          # 👈 optional: everything for the TV goes in here
    notif_type: stream           # which kind of card: see the table below
    entity_id: camera.front_door # what to show
    config:                      # 👈 optional: how it looks
      position: top-right
      duration: 20
```

### What kind of card? `notif_type`

| `notif_type` | Shows | Example |
| :--- | :--- | :--- |
| `info`, `alert`, `status`, `warning` | A coloured card with a title and message. A notification with only a title and message is an `info` card _(from 2026.12.0)_ | [Info cards](Mobile-Push-notification-types#info-cards) |
| `image` | A picture | [Image](Mobile-Push-notification-types#image) |
| `stream`, or _(none)_ with a camera's `entity_id` | A camera: live video, a picture, or both | [Camera](Mobile-Push-notification-types#camera) |
| `weather`, `time`, `transit`, `calendar` | A ready-made information card | [Information cards](Mobile-Push-notification-types#information-cards) |

See them all, with pictures, in **[Notification types](Mobile-Push-notification-types)**.

### Reference: `data`

| Param | Type | What it does | Default |
| :--- | :--- | :--- | :--- |
| `notif_type` | text | The kind of card, from the table above | a camera |
| `entity_id` | text | The camera to show, such as `camera.front_door` | |
| `camera_name` | text | The camera's name on the card | |
| `video` | text | `hls` for the camera's live video from Home Assistant (the most reliable), an `rtsp://…` address, or `unset` for no video | |
| `image` | text | The full address of a picture, such as `http://192.168.1.10:8123/local/snapshot.jpg` | |
| `icon` | text | The full address of a small icon shown beside the text | |
| `filter` | text | A label to group notifications in the history, such as `person` or `doorbell` | |
| `tag` | text | A name for this notification, so it can be [closed](Mobile-Push-notification-commands#clear_notification-close-a-notification) or [answered](Mobile-Push-notification-actions) | |
| `actions` | list | Up to three [buttons](Mobile-Push-notification-actions) | |
| `clickAction` | text | What <kbd>OK</kbd> on the notification [opens](Mobile-Push-notification-actions#click-to-open-clickaction): `entityId:camera.front_door` or a dashboard path | |
| `config` | settings | How it looks: the next table. Optional | |

### Reference: `config`

All optional: anything you leave out takes the default here.

| Param | Values | Default |
| :--- | :--- | :--- |
| `position` | `top-left`, `top-right`, `bottom-left`, `bottom-right` or `center` | `bottom-right` |
| `duration` | Seconds on screen | `5` |
| `fontsize` | `small`, `medium`, `large` or `max` | `medium` |
| `width` | The card's width in dp: `240`, or `480` for twice as wide | `240` |
| `color` | The card: `grey`, `black`, `indigo`, `green`, `red`, `cyan`, `teal`, `amber`, `pink`, or a colour such as `"#FFF8E1"`. The text turns black or white to suit it | `#282C35`, dark |
| `priority_color` | The bar on the left of an info card, such as `"#FF6F00"` | by type: [see Colours](Mobile-Push-notification-types#-colours) |
| `transparency` | How solid the card is: `5` solid, `0` 80%, `4` 75%, `3` half, `2` a quarter. Avoid `1`: it makes the card invisible | `5` |
| `show_frame` | `true` or `false`: the border round a camera | `true` |
| `audio` | `true` plays a camera's [sound](Camera-sound) | silent |
| `volume` | The camera's sound level, `0` to `100` | `100` |

**Several at once:** notifications at different positions show together. A new one at the same position replaces the old one.

> [!TIP]
> **Check the spelling of every key and value.** A key the app doesn't know is ignored, so a misspelt one changes nothing. A colour it can't read, such as `orange`, gives the default colour _(from 2026.12.0)_. Before that, it could crash the app, and the fix was to [reset the app](How-to-reset-ha-tv).

### Where to next?

| | |
| :--- | :--- |
| 🖼️ [Notification types](Mobile-Push-notification-types) | Every kind of card, with a picture and an example |
| 📹 [Camera snapshot automation](Mobile-Push-notification-camera-snapshot-example-automation) | A camera pop-up from a button press or a motion sensor |
| 🚪 [Doorbell: person detected](Mobile-Push-notification-Detect-person) | A Nest doorbell's person alert, with its picture |
| 🔘 [Buttons and click to open](Mobile-Push-notification-actions) | Answer a notification with the remote |
| 🎬 [Commands](Mobile-Push-notification-commands) | Make the TV do something, with nothing shown |
| 🔊 [Camera sound](Camera-sound) | Hear a camera in a notification |

### The notification history

Notifications sent without a `notif_type` that have a `video`, an `image` or a camera's `entity_id` are kept on the **Notifications** tab, newest first, with their picture. They're kept even if the picture doesn't load and an info card is shown instead. A notification with none of these, such as one with only a title and message (with or without `config`), is shown but not kept. In **Quick Settings** (top right of the main screen), **Pause notifications** stops them appearing for a while, and **Clear notifications** empties the history.
