### Example notification for displaying a notification when the camera detects a person

**NOTE:** this example uses a Google Nest Hello Video doorbell:

**CAUTION:** Be very careful with variable and properties being sent to HA TV Dashboard, mispelled variables and properties can corrupt the internal database. The only fix is a reset of the app!

```yaml
alias: Notify when Nest doorbell detects a person on Lounge TV
description: ""
trigger:
  - platform: device
    device_id: <camera-device-id>
    domain: nest
    type: camera_person
condition: []
action:
  - variables:
      local_ip: |
        http://{{ states('sensor.local_ip') }}:8123
      image: >-
        http://<host-ip-address>:8123/api/nest/event_media/{{trigger.event.data.device_id}}/{{ trigger.event.data.nest_event_id}}/thumbnail
      video: >-
        http://<host-ip-address>:8123/api/nest/event_media/{{trigger.event.data.device_id}}/{{ trigger.event.data.nest_event_id }}
  - service: notify.mobile_app_loungetv
    metadata: {}
    data:
      message: Person detected
      title: Front door
      data:
        image: "{{ image }}"
        video: "{{ video }}"
        filter: person
        entity_id: camera.front_door
        camera_name: Front Door
        live_feed: hls
        config:
          fontsize: medium
          position: bottom-right
          duration: 2
          transparency: 5
          color: grey
          interrupt: 1
          image: "{{ image }}"
          icon: http://<host-ip-address>:8123/local/nest/nest_doorbell_150px.png
    enabled: true
mode: single
```