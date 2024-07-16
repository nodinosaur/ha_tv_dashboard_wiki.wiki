## Using the _Notifications for Android TV / Fire TV_ integration

The examples below react to a trigger from a camera, take a snapshot from the camera then post the notification via _NfATv_.

**CAUTION:** Be very careful with variable and properties being sent to HA TV Dashboard, mispelled variables and properties can corrupt the internal database. The only fix is a reset of the app!

```yaml
alias: Notify - Nest doorbell pressed on Lounge TV - NfATV
description: Notification for Android TV
trigger:
  - platform: device
    device_id: <camera-device-id>
    domain: nest
    type: doorbell_chime
condition: []
action:
  - variables:
      local_ip: |
        http://{{ states('sensor.local_ip') }}:8123
      filename: |
        /config/www/tmp/front_door_{{ now().strftime('%Y%m%d-%H%M%S') }}.jpg
      accessPath: |
        {{ filename | replace('/config/www','/local') }}
      picture: |
        {%- if trigger.event != null %} 
          http://{{ states('sensor.local_ip') }}:8123/api/nest/event_media/{{ trigger.event.data.device_id }}/{{ trigger.event.data.nest_event_id }}/thumbnail
        {% else %} 
          unset
        {% endif -%}
      video: |
        {%- if trigger.event != null %} 
          http://{{ states('sensor.local_ip') }}:8123/api/nest/event_media/{{trigger.event.data.device_id }}/{{ trigger.event.data.nest_event_id }}
        {% else %} 
          unset
        {% endif -%}
      live_feed: hls
  - service: camera.snapshot
    target:
      entity_id: camera.front_door
    data:
      filename: "{{ filename }}"
    enabled: true
  - delay:
      hours: 0
      minutes: 0
      seconds: 0
      milliseconds: 400
    enabled: true
  - service: notify.lounge_tv
    data:
      title: Front door
      message: |
        '{
          "message":"Doorbell pressed",
          "filter":"doorbell",
          "entity_id":"camera.front_door",
          "camera_name":"Front Door",
          "live_feed":"{{ live_feed }}",
          "picture":"{{ picture }}",
          "video":"{{ video }}"
         }'
      data:
        fontsize: medium
        position: bottom-right
        duration: 10
        transparency: 100%
        color: grey
        interrupt: 1
        image:
          path: "{{ filename }}"
        icon:
          path: /config/www/nest/nest_doorbell_150px.png
mode: single
```