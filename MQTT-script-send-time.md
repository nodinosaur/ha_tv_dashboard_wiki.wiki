
![Select Home Assistant Instance](images/script-mqtt-time.png)

```yaml
alias: Send Time by MQTT to TV
sequence:
  - service: mqtt.publish
    data:
      qos: 0
      retain: false
      topic: tv/dashboard/command
      payload_template: |-
        time:
          local: {{ states("sensor.time") }}
mode: single
icon: hass:home-clock-outline
```

#### Additional info:
- Call the script from a button as shown [here](layout-MQTT-script-buttons)

- Add voice functionality as shown [here](Google-Assistant-Automations-Execute-script)