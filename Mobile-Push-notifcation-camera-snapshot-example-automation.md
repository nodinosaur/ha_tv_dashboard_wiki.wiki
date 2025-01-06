## Here is a sample test HA Automation

Create an `Input Button Helper` called `Camera Snapshot Notification` and add a `Tile` card with `input_button.camera_snapshot_notification` as the entity. When you tap the card it will execute the automation below

```yaml
alias: Camera Snapshot notification
description: ""
triggers:
  - entity_id:
      - input_button.camera_snapshot_notification
    to: null
    trigger: state
conditions: []
actions:
  - variables:
      local_ip: http://{{ states('sensor.local_ip') }}:8123
      image: |
        /config/www/snapshot/front_cam_{{ now().strftime('%Y%m%d-%H%M%S') }}.jpg
      image_path: |
        {{ local_ip }}{{ image | replace('config/www', 'local') }}
  - target:
      entity_id: camera.front_cam
    data:
      filename: "{{ image }}"
    action: camera.snapshot
  - delay:
      hours: 0
      minutes: 0
      seconds: 1
      milliseconds: 0
  - metadata: {}
    data:
      message: UFO Detected
      title: Front Cam
      data:
        image: "{{ image_path }}"
        video: hls
        icon: "{{ local_ip }}/local/nest/nest_camera_150px.png"
        filter: doorbell
        entity_id: camera.front_cam
        camera_name: Front Cam
        config:
          fontsize: medium
          position: bottom-right
          duration: 10
          transparency: 5
          color: grey
          interrupt: 1
    action: notify.mobile_app_emulatortv
mode: single
```

if you have a Nest camera then the snapshot process is simpler as it is already available and you do not need to take a camera snapshot just add the path to the generated thumbnail:

```yaml
variables:
  local_ip: http://{{ states('sensor.local_ip') }}:8123
  image: "{{ local_ip }}/api/nest/event_media/{{ trigger.event.data.device_id }}/{{ trigger.event.data.nest_event_id }}/thumbnail"
  # and you don't need image_path
```