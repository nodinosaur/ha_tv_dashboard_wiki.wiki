
![Select Home Assistant Instance](images/script-mqtt-calendar-event.png)

```yaml
alias: Send Today Calendar Events by MQTT to TV
sequence:
  - service: mqtt.publish
    data:
      qos: 0
      retain: false
      topic: tv/dashboard/command
      payload_template: |-
        calendar:
          message: {{ state_attr("calendar.local", "message") }}
          description: {{ state_attr("calendar.local", "description") }}
          start_time: {{ state_attr("calendar.local", "start_time") }}
mode: single
icon: hass:calendar-arrow-right
```

#### Additional info:
- Call the script from a button as shown [here](layout-MQTT-script-buttons)

- Add voice functionality as shown [here](Google-Assistant-Automations-Execute-script)