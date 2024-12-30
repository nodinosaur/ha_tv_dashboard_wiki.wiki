## Using the _Mobile notification_ integration

The following options specify the data for a notification using _Home Assistant TV Dashboard_ .

### Standard Mobile app `notify` variables, 

see: [integrations/notify](https://www.home-assistant.io/integrations/notify)

| Param         | Type     | Values
| :------------ | :------- | :-----
| `title`       | `String` | A description of the action. i.e. Person detected
| `message`     | `String` | A description of the action. i.e. Person detected
| `data`        | `String` | `YAML` data config below

### `data` Configuration variables

| Param         | Type     | Values
| :------------ | :------- | :-----
| `filter`      | `String` | Group notifications by filter types. i.e. person, doorbell
| `entity_id`   | `String` | The camera entity id to fetch the feed from 
| `camera_name` | `String` | The name of the camera 
| `video`       | `String` | The type of live feed: `hls`, `rstp://<path to feed>`  (needs testing), `http://<path to feed>` (needs testing) or `unset` for when no video is to be shown
| `image`       |  `String` | full path to the image i.e `http://<host-ip-address>:8123/local/tmp/front_door_test_image.jpg`
| `icon`        |  `String` | full path to the image i.e `http://<host-ip-address>:8123/local/nest/nest_doorbell_150px.png`
| `config`      | `String` | `YAML` config below

### `config` Configuration variables

| Param          | Type      | Values
| :------------- | :-------- | :-----
| `color`        | `String`  | `grey`, `black`, `indigo`, `green`, `red`, `cyan`, `teal`, `amber`, `pink`. Enhancement; add your own custom color. i.e. `#282C35`
| `duration`     | `Int`     | The duration in seconds for which the notification will be displayed
| `fontsize`     | `String`  | `small`, `medium`, `large` or `max`
| `position`     | `String`  | `bottom-right`, `bottom-left`, `top-right`, `top-left`, `center`
| `transparency` | `Int`     | `0` is `80%`, `1` is `0%`, `2` is `25%`, `3` is `50%`, `4` is 75%, `5` is `100%`
| `width`        | `Int`     | _Optional_. Units are Android's *Device Independent Pixels*  default size is `240`, `480` is double etc. Increments in units of `4dp`
| `show_frame`   | `Boolean` | _Optional_. `true` or `false`. Default is `true`.


**CAUTION:** Be very careful with variable and properties being sent to HA TV Dashboard, mispelled variables and properties can corrupt the internal database. The only fix is a reset of the app!

### Example `YAML`:

```yaml
service: notify.mobile_app_emulatortv
data:
  data:
    video: hls
    image: http://<host-ip-address>:8123/local/tmp/front_door_test_image.jpg
    icon: http://<host-ip-address>:8123/local/nest/nest_doorbell_150px.png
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
      image: http://<host-ip-address>:8123/local/tmp/front_door_test_image.jpg
      icon: http://<host-ip-address>:8123/local/nest/nest_doorbell_150px.png
  title: Front Cam
  message: Person detected
```

**In `UI` mode**

![mobile notification dev tools test](images/mobile-push-notification-dev-tools-test-01.png)

**In `YAML` mode**

![mobile notification dev tools test](images/mobile-push-notification-dev-tools-test-02.png)


### Example _Mobile notification_ automations:

The examples below react to a trigger from a camera, take a snapshot from the camera then post the notification via _NfATv_

- [Mobile Push notification Detect person](Mobile-Push-notification-Detect-person)
- [Mobile Push notification Pressed](Mobile-Push-notification-Pressed)

