### Send (notify) WebSocket connection state to TV

![Select Home Assistant Instance](images/script-mqtt-websocket_state.png)

This is *optional* and used for debugging purposes.

To add this create a new script, navigate as follows:

`Settings` → `Automations & Scenes` → `Scripts` → `+ Add Script` → `Create new script` → `Overflow menu (3 dots)` → `Edit in YAML`

```yaml
alias: Send Websocket state by MQTT to TV
sequence:
  - service: mqtt.publish
    data:
      qos: 0
      retain: false
      topic: tv/dashboard/command
      payload_template: |-
        websocket:
          local: {{ states("sensor.time") }} 
mode: single
icon: hass:connection
```

#### Additional info:
- Call the script from a button as shown [here](layout-MQTT-script-buttons)
