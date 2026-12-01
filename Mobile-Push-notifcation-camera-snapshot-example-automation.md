## 📹 Camera pop-up automations

Show a camera on the TV when something happens: motion in the drive, the doorbell, a button on your dashboard.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/showcase/camera-popup.jpg" alt="A camera pop-up over a film" width="820">
</p>

### The simple way: live video

Since 2026.12.0 the TV takes its own picture from the camera while the video starts, so all you need is the camera's `entity_id`.

```yaml
alias: Driveway motion, show on the TV
triggers:
  - trigger: state
    entity_id: binary_sensor.driveway_motion
    to: "on"
conditions:
  - condition: state
    entity_id: media_player.living_room_tv   # only when the TV is on
    state:
      - "on"
      - playing
      - paused
      - idle
actions:
  - action: notify.mobile_app_<tv>
    data:
      title: Driveway
      message: Movement in the drive
      data:
        entity_id: camera.driveway
        camera_name: Driveway
        video: hls
        filter: motion
        config:
          position: top-right
          width: 480
          duration: 20
mode: single
max_exceeded: silent
```

`mode: single` with `max_exceeded: silent` stops a busy sensor sending a new pop-up every few seconds. Leave out the condition if you don't have a media player for the TV.

### With a snapshot of the moment

To show a still of exactly what triggered it, save a snapshot first and send its address as `image`.

<details>
<summary><b>Before you start: Local IP and the <code>www</code> folder</b></summary>

- Add the **[Local IP](https://www.home-assistant.io/integrations/local_ip)** integration. It gives you `sensor.local_ip`, the server's address on your network.
- Files in Home Assistant's `/config/www` folder are served at `http://<server>:8123/local/…`. Create a `snapshot` folder in it.
- Allow Home Assistant to write there by adding it to [`allowlist_external_dirs`](https://www.home-assistant.io/integrations/homeassistant/#allowlist_external_dirs) in `configuration.yaml`:

```yaml
homeassistant:
  allowlist_external_dirs:
    - /config/www/snapshot
```

</details>

To try it, make a **Button** helper called `Camera snapshot notification` (**Settings → Devices & services → Helpers → + Create helper → Button**) and put it on a dashboard as a Tile card. Each press runs this automation:

```yaml
alias: Camera snapshot notification
triggers:
  - trigger: state
    entity_id: input_button.camera_snapshot_notification
actions:
  - variables:
      server: "http://{{ states('sensor.local_ip') }}:8123"
      file: "/config/www/snapshot/front_cam_{{ now().strftime('%Y%m%d-%H%M%S') }}.jpg"
      picture: "{{ server }}{{ file | replace('/config/www', '/local') }}"
  - action: camera.snapshot
    target:
      entity_id: camera.front_cam
    data:
      filename: "{{ file }}"
  - delay:
      seconds: 1
  - action: notify.mobile_app_<tv>
    data:
      title: Front Cam
      message: Snapshot taken
      data:
        image: "{{ picture }}"
        video: hls
        icon: "{{ server }}/local/nest/nest_camera_150px.png"
        filter: snapshot
        entity_id: camera.front_cam
        camera_name: Front Cam
        config:
          fontsize: medium
          position: bottom-right
          duration: 10
          color: grey
mode: single
```

The icon is one of the [graphical assets](Graphical-assets): save it to `/config/www/nest/`.

> [!TIP]
> Snapshots pile up. A weekly [shell command](https://www.home-assistant.io/integrations/shell_command/) such as `find /config/www/snapshot -name '*.jpg' -mtime +7 -delete` keeps the folder small.

### Got a Nest camera?

Nest already makes a picture for every event, so there's no snapshot to take. Use the event's thumbnail as the `image`:

```yaml
image: >-
  http://{{ states('sensor.local_ip') }}:8123/api/nest/event_media/{{ trigger.event.data.device_id }}/{{ trigger.event.data.nest_event_id }}/thumbnail
```

The full automation is in [Nest doorbell: person detected](Mobile-Push-notification-Detect-person).

### More ideas

- 🔊 Add `audio: true` to `config` to [hear the camera](Camera-sound), for a baby monitor or the front door.
- 🔘 Add [buttons](Mobile-Push-notification-actions) such as **Unlock** and **Ignore**.
- 👉 Add `clickAction: "entityId:camera.driveway"` so <kbd>OK</kbd> opens the camera full screen.
- 📦 Prefer clicking to typing? Import the **Stream Camera on Trigger** [blueprint](https://github.com/nodinosaur/ha_tv_dashboard_blueprints).
