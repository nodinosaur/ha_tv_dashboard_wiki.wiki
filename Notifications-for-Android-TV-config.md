## Using the _Notifications for Android TV / Fire TV_ integration


_Home Assistant TV Dashboard_ supports nearly all of the configuration parameters that are presented by [Notifications for Android TV / Fire TV](https://www.home-assistant.io/integrations/nfandroidtv) [NfATv]. The following options specify the data for a notification using _NfATv_.


### Configuration variables

| Param          | Type      | Values
| :------------- | :-------- | :-----
| `color`        | `String`  | `grey`, `black`, `indigo`, `green`, `red`, `cyan`, `teal`, `amber`, `pink`. Enhancement; add your own custom color. i.e. `#282C35`
| `duration`     | `Int`     | The duration in seconds for which the notification will be displayed
| `fontsize`     | `String`  | `small`, `medium`, `large` or `max`
| `position`     | `String`  | `bottom-right`, `bottom-left`, `top-right`, `top-left`, `center`
| `transparency` | `String`  | `0%`, `25%`, `50%`, `75%`, `100%`
| `interrupt`    | `Boolean` | Not supported
| `timeout`      | `Int`     | Not supported


### Service data
| Param   | Child param | Description
| :------ | :---------- | :----------
| `image` |             |  
|         | `path`      | Local path of an image file.
|         | `url`       | Url of an image file.
| `icon`  |             |  
|         | `path`      | Local path of an image file.
|         | `url`       | Url of an image file.


### Example of basic _Notifications for Android TV / Fire TV integration_ config data:


```yaml
- service: notify.lounge_tv
  data:
    title: Front door
    message: Person detected
    data: 
      fontsize: large
      position: center
      duration: 5
      transparency: 50%
      color: red
      # interrupt: 1 # interrupt is not supported
      image:
        url: https://androidalliance.co.uk/wp-content/uploads/2023/04/homeassistant-1920x1080-1.jpg
      # username: imageUsername # Not supported
      # password: imagePassword # Not supported
      # auth: basic # Not supported
      icon: 
        path: /config/www/nest/nest_doorbell_150px.png
      # username: iconUsername # Not supported
      # password: iconPassword # Not supported
      # auth: digest # Not supported
```

## _Home Assistant TV Dashboard_ enhancements 

_Home Assistant TV Dashboard_ brings an enhancement that allows the notification to use the _NfATv_ integration *and* display a video feed in the notfication popup displayed with _Home Assistant TV Dashboard_.


### Configuration variables

| Param         | Type     | Values
| :------------ | :------- | :-----
| `message`     | `String` | A description of the action. i.e. Person detected
| `filter`      | `String` | Group notifications by filter types. i.e. person, doorbell
| `entity_id`   | `String` | The camera entity id to fetch the feed from 
| `camera_name` | `String` | The name of the camera 
| `video`   | `String` | The type of live feed: `hls`, `rstp://<path to feed>`  (needs testing), `http://<path to feed>` (needs testing) or `unset` for when no video is to be shown


**CAUTION:** Be very careful with variable and properties being sent to HA TV Dashboard, mispelled variables and properties can corrupt the internal database. The only fix is a reset of the app!

### Example of enhanced _Notifications for Android TV / Fire TV integration_ config data for _Home Assistant TV Dashboard_:

```yaml
- service: notify.lounge_tv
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
      color: "#282C35"
      # interrupt: 1 # interrupt is not supported
      image:
        url: https://androidalliance.co.uk/wp-content/uploads/2023/04/homeassistant-1920x1080-1.jpg
        # username: imageUsername # Not supported
        # password: imagePassword # Not supported
        # auth: basic # Not supported
      icon: 
        path: /config/www/nest/nest_doorbell_150px.png
        # username: iconUsername # Not supported
        # password: iconPassword # Not supported
        # auth: digest # Not supported
```

### Example _Notifications for Android TV / Fire TV_ automations:

The examples below react to a trigger from a camera, take a snapshot from the camera then post the notification via _NfATv_

- [Notifications for Android TV Detects Person](Notifications-for-Android-TV-Detects-Person)
- [Notifications for Android TV Pressed](Notifications-for-Android-TV-Pressed)