## ▶️ Dashboard buttons for the MQTT scripts

<p align="center"><img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/layout-buttons.jpg" alt="Five buttons on a Home Assistant dashboard" width="360"></p>

One press, one card on the TV. Add this to any dashboard: **✏️ Edit dashboard → + Add card → Manual**, paste and save.

```yaml
type: grid
square: true
columns: 2
cards:
  - type: button
    entity: script.send_weather_by_mqtt_to_tv
    tap_action:
      action: toggle
  - type: button
    entity: script.send_time_by_mqtt_to_tv
    tap_action:
      action: toggle
  - type: button
    entity: script.send_transit_by_mqtt_to_tv
    tap_action:
      action: toggle
  - type: button
    entity: script.send_today_calendar_by_mqtt_to_tv
    tap_action:
      action: toggle
  - type: button
    entity: script.send_websocket_state_by_mqtt_to_tv
    tap_action:
      action: toggle
```

For a script, `toggle` runs it. Check the script names match yours in **Settings → Automations & scenes → Scripts**.

The scripts: [Time](MQTT-script-send-time) · [Weather](MQTT-script-send-weather) · [Tube status](MQTT-script-send-tube) · [Calendar](MQTT-script-send-today-calendar-events) · [Connection](MQTT-script-show-websocket-state)
