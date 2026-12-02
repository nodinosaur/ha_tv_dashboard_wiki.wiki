## 🌤️ Show the weather on the TV

<p align="center"><img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/script-mqtt-weather.png" alt="The weather card on Google TV" width="640"></p>

The temperature and conditions, with a day or night icon from the [Sun](https://www.home-assistant.io/integrations/sun) integration. Needs [MQTT set up](HA-TV-Dashboard-configure-mqtt) and a weather integration, such as [Met.no](https://www.home-assistant.io/integrations/met) or the [Met Office](https://www.home-assistant.io/integrations/metoffice).

Add it in **Settings → Automations & scenes → Scripts → + Add script → Create new script**, then ⋮ → **Edit in YAML**. Change `weather.forecast_home` to your weather entity, then save:

```yaml
alias: Send Weather by MQTT to TV
icon: mdi:weather-cloudy-arrow-right
mode: single
variables:
  weather_entity: weather.forecast_home   # 👈 yours
sequence:
  - action: mqtt.publish
    data:
      topic: tv/dashboard/lounge_tv/command   # your TV's Base Topic, then /command
      payload: |-
        weather:
          temperature: {{ state_attr(weather_entity, 'temperature') }}
          temperature_unit: "{{ state_attr(weather_entity, 'temperature_unit') }}"
          conditions: "{{ state_translated(weather_entity) }}"
          state: "{{ states(weather_entity) }}"
          sun: "{{ states('sun.sun') }}"
          time: "{{ now().strftime('%H:%M') }}"
```

### Use it

- ▶️ Put it on a dashboard as a [button](Layout-MQTT-script-buttons), or say it to [Google Assistant](Google-Assistant-Automations-Execute-script).
- 🔔 No MQTT? Send the same card as a [notification](Mobile-Push-notification-types#-weather), or import the **Weather to TV** [blueprint](https://github.com/nodinosaur/ha_tv_dashboard_blueprints).
