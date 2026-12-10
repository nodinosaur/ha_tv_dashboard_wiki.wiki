## 🚪 Nest doorbell on the TV

When your Google Nest doorbell sees a person, or someone rings, show the doorbell over whatever you're watching: Nest's own picture of the moment, then the live video.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/showcase/camera-popup.jpg" alt="A doorbell pop-up over a film" width="820">
</p>

You'll need the **[Google Nest](https://www.home-assistant.io/integrations/nest/)** integration, and the [doorbell icon](Graphical-assets) saved in `/config/www/nest/` (optional).

### Person detected

Make a new automation, open ⋮ → **Edit in YAML**, and paste this. Then switch back to the visual editor and pick your doorbell in the trigger: the editor fills in its device ID.

```yaml
alias: Doorbell, person detected, show on the TV
triggers:
  - trigger: device
    device_id: <your-doorbell-device-id>
    domain: nest
    type: camera_person
actions:
  - variables:
      server: "http://{{ states('sensor.local_ip') }}:8123"
      picture: >-
        {{ server }}/api/nest/event_media/{{ trigger.event.data.device_id }}/{{ trigger.event.data.nest_event_id }}/thumbnail
  - action: notify.mobile_app_<tv>
    data:
      title: Front door
      message: Person detected
      data:
        image: "{{ picture }}"
        video: hls
        icon: "{{ server }}/local/nest/nest_doorbell_150px.png"
        filter: person
        entity_id: camera.front_door
        camera_name: Front Door
        clickAction: "entityId:camera.front_door"
        config:
          fontsize: medium
          position: bottom-right
          duration: 15
          color: grey
mode: single
max_exceeded: silent
```

`clickAction` lets you press <kbd>OK</kbd> on the pop-up to open the doorbell full screen in the app.

### Someone rang the bell

The same automation, with a different trigger and message. Add sound, so you hear who's there:

<details>
<summary><b>Show the YAML</b></summary>

```yaml
alias: Doorbell pressed, show and play on the TV
triggers:
  - trigger: device
    device_id: <your-doorbell-device-id>
    domain: nest
    type: doorbell_chime
actions:
  - variables:
      server: "http://{{ states('sensor.local_ip') }}:8123"
      picture: >-
        {{ server }}/api/nest/event_media/{{ trigger.event.data.device_id }}/{{ trigger.event.data.nest_event_id }}/thumbnail
  - action: notify.mobile_app_<tv>
    data:
      title: Front door
      message: Someone rang the bell
      data:
        image: "{{ picture }}"
        video: hls
        icon: "{{ server }}/local/nest/nest_doorbell_150px.png"
        filter: doorbell
        entity_id: camera.front_door
        camera_name: Front Door
        tag: doorbell
        config:
          position: top-right
          width: 480
          duration: 30
          audio: true
          volume: 60
mode: single
max_exceeded: silent
```

</details>

### Answer it from the sofa


<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/notification-camera-buttons.jpg" alt="A camera notification with Unlock and Ignore buttons" width="420">
</p>

Add buttons, and the TV can unlock the door. See [Notification buttons](Mobile-Push-notification-actions) for the automation that waits for the press.

```yaml
        actions:
          - action: UNLOCK_FRONT_DOOR
            title: Unlock
          - action: IGNORE
            title: Ignore
```

### Not a Nest?

Any camera works. Leave out `image` and the TV takes its own picture from the camera: see [Camera pop-up automations](Mobile-Push-notification-camera-snapshot-example-automation).
