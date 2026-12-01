### Example notification of additional notification types

<details><summary>Info types</summary>

*alert | default | info | status | warning*

### Simple example.

```yaml
action: notify.mobile_app_emulatortv
data:
  data:
    notif_type: info
    config:
      priority_color: "#4085F3"
      color: "#BDE2FF"
  message: Alien detected
  title: UFO detected
```

</details>

---

<details><summary>Image</summary>

### Simple example.

```yaml
action: notify.mobile_app_emulatortv
data:
  data:
    notif_type: image
    image: http://192.168.86.15:8123/local/tmp/ha_tv_dash.png
    config:
  message: ""
```

### Detailed example.

```yaml
action: notify.mobile_app_emulatortv
data:
  data:
    notif_type: image
    image: http://192.168.86.15:8123/local/tmp/ha_tv_dash.png
    config:
      duration: 30
      position: bottom-left
      transparency: 2
  message: ""
```
</details>

---

<details><summary>Camera streaming</summary>

### Simple example.

```yaml
action: notify.mobile_app_emulatortv
data:
  message: ""
  data:
    notif_type: stream
    video: hls
    filter: null
    entity_id: camera.driveway_cam
    config:
      position: bottom-left
      duration: 30
      show_frame: false
```

### Detailed example.

```yaml
action: notify.mobile_app_emulatortv
data:
  message: ""
  title: Driveway Cam
  data:
    notif_type: stream
    video: hls
    image: null
    icon: http://192.168.86.15:8123/local/nest/nest_doorbell_150px.png
    filter: null
    entity_id: camera.driveway_cam
    camera_name: Driveway Cam
    config:
      fontsize: medium
      position: top-right
      duration: 30
      transparency: 5
      color: "#282C35"
      show_frame: true
```

</details>

---

Info, image and camera notifications can also have buttons, and can open a camera or dashboard: see [Notification buttons and click to open](Mobile-Push-notification-actions). To make the TV do something without showing anything, see [Notification commands](Mobile-Push-notification-commands).
