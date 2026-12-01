## Using the _Mobile notification_ integration

The following options specify the data for a notification using _Home Assistant TV Dashboard_ .

### Standard Mobile app `notify` variables, 

see: [integrations/notify](https://www.home-assistant.io/integrations/notify)

| Param         | Type     | Values | Default Value | Optional |
| :------------ | :------- | :----- | :------ | :------ |
| `title`       | `String` | A description of the action. i.e. Person detected | `""` | ✓ |
| `message`     | `String` | A description of the action. i.e. Person detected | not set | ✗ |
| `data`        | `String` | `YAML` data config below | not set | ✗ |

### `data` Configuration variables

| Param         | Type     | Values | Default Value | Optional |
| :------------ | :------- | :----- | :------ | :------ |
| `filter`      | `String` | Group notifications by filter types. i.e. person, doorbell | `""` | ✓ |
| `entity_id`   | `String` | The camera entity id to fetch the feed from | not set | ✗ |
| `camera_name` | `String` | The name of the camera | `""` | ✓ |
| `video`       | `String` | The type of live feed: `hls`(_works reliably_), `rstp://<path to feed>`  (_fails with some devices_), `http://<path to feed>` (_currently broken_) or `unset` for when no video is to be shown | `""` | ✓ |
| `image`       | `String` | full path to the image i.e `http://<ha-ip-address>:8123/local/tmp/front_door_test_image.jpg`| `""` | ✓ |
| `icon`        | `String` | full path to the image i.e `http://<ha-ip-address>:8123/local/nest/nest_doorbell_150px.png`| `""` | ✓ |
| `config`      | `String` | `YAML` config below required | not set | ✗ |
| `tag`         | `String` | A name for the notification, so it can be closed with [`clear_notification`](Mobile-Push-notification-commands) and recognised in [button events](Mobile-Push-notification-actions). _From 2026.12.0_ | not set | ✓ |
| `actions`     | `List`   | Up to three buttons, each with `action` and `title`. See [Notification buttons and click to open](Mobile-Push-notification-actions). _From 2026.12.0_ | not set | ✓ |
| `clickAction` | `String` | What OK on the notification opens: `entityId:camera.<name>` or a dashboard path such as `/lovelace/cameras`. See [Notification buttons and click to open](Mobile-Push-notification-actions). _From 2026.12.0_ | not set | ✓ |

### `config` Configuration variables

| Param          | Type      | Values | Default Value | Optional |
| :------------- | :-------- | :----- | :------ | :------ |
| `color`        | `String`  | `grey`, `black`, `indigo`, `green`, `red`, `cyan`, `teal`, `amber`, `pink`. Enhancement; add your own custom color. i.e. `#282C35` | not set | ✗ |
| `duration`     | `Int`     | The duration in seconds for which the notification will be displayed | `5` | ✓ |
| `fontsize`     | `String`  | `small`, `medium`, `large` or `max` | `medium` | ✗ |
| `position`     | `String`  | `bottom-right`, `bottom-left`, `top-right`, `top-left`, `center` | `bottom-right` | ✓ |
| `transparency` | `Int`     | `0` is `80%`, `1` is `0%`, `2` is `25%`, `3` is `50%`, `4` is 75%, `5` is `100%` | `5` | ✓ |
| `width`        | `Int`     | Units are Android's *Device Independent Pixels*  default size is `240`, `480` is double etc. Increments in units of `4dp` | `240` | ✓ |
| `show_frame`   | `Boolean` | `true` or `false`. | `true` | ✓ |
| `audio`        | `Boolean` | `true` plays the camera's sound (camera notifications only). See [Camera sound](Camera-sound). _From 2026.12.0_ | silent | ✓ |
| `volume`       | `Int`     | The camera's sound level, `0` to `100`, used with `audio: true`. _From 2026.12.0_ | `100` | ✓ |


**CAUTION:** Be very careful with variable and properties being sent to HA TV Dashboard, mispelled variables and properties can corrupt the internal database. The only fix is a reset of the app!

#### Example Developer Tools => Actions `YAML`:

```yaml
action: notify.mobile_app_emulatortv
data:
  data:
    video: hls
    image: http://<ha-ip-address>:8123/local/tmp/front_door_test_image.jpg
    icon: http://<ha-ip-address>:8123/local/nest/nest_doorbell_150px.png
    filter: person
    entity_id: camera.front_cam
    camera_name: Front Cam
    config:
      fontsize: medium
      position: bottom-right
      width: 240
      show_frame: true
      duration: 8
      transparency: 5
      color: grey
  title: Front Cam
  message: Person detected
```

#### The minimum you could send but should choose an `image` or `video`:

```yaml
action: notify.mobile_app_emulatortv
data:
  data:
    video: hls # <= OPTIONAL
    image: http://<ha-ip-address>:8123/local/tmp/front_door_snapshot.jpg # <= OPTIONAL
    icon: http://<ha-ip-address>:8123/local/nest/nest_camera_150px.png # <= OPTIONAL
    entity_id: camera.front_cam # <= REQUIRED
    camera_name: Front Cam  # <= OPTIONAL
    config:
      fontsize: medium # <= OPTIONAL
      color: "#282C35" # <= OPTIONAL
  message: Alien detected
```

#### The very minimum you could send but won't show image, icon or video:

```yaml
action: notify.mobile_app_emulatortv
data:
  data:
    entity_id: camera.front_cam
    config:
  message: Alien detected
```

**In `UI` mode**

![mobile notification dev tools test](images/mobile-push-notification-dev-tools-test-01.png)

**In `YAML` mode**

![mobile notification dev tools test](images/mobile-push-notification-dev-tools-test-02.png)


### Buttons, commands and sound

- [Notification buttons and click to open](Mobile-Push-notification-actions): buttons that run an automation, and OK to open a camera or dashboard
- [Notification commands](Mobile-Push-notification-commands): open an app, control media, set the volume and more, with nothing shown
- [Camera sound](Camera-sound): hear a camera in a notification

### Example _Mobile notification_ automations:

- [Mobile Push Notifcation Camera Snapshot Example Automation](Mobile-Push-notifcation-camera-snapshot-example-automation)

The examples below react to a trigger from a camera, take a snapshot from the camera then post the notification via _NfATv_

- [Mobile Push notification Detect person](Mobile-Push-notification-Detect-person)
- [Mobile Push notification Pressed](Mobile-Push-notification-Pressed)

