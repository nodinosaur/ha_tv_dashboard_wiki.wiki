## 🗣️ Ask Google Assistant to show it on the TV

Say "Hey Google, weather" and the weather card appears on the TV. This works with any of the [MQTT scripts](HA-TV-Dashboard-configure-mqtt#-ready-made-scripts), or any script that sends a notification.

### Before you start

Your scripts need to reach Google Assistant, either through **[Home Assistant Cloud](https://www.nabucasa.com/config/google_assistant/)** or the **[Google Assistant](https://www.home-assistant.io/integrations/google_assistant/)** integration. Scripts appear in Google Home as **scenes**.

### Make a routine in the Google Home app

For each script, make a routine started by a voice command, with an action that activates the script's scene. The Google Home app's menus change often; look for **Automations**, then **+**.

| When I say… | Activate the scene | Shows on the TV |
| :--- | :--- | :--- |
| _"Tube status"_ | Send Transit by MQTT to TV | <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/script-mqtt-tube-status.png" alt="Tube status card" width="260"> |
| _"Weather"_ | Send Weather by MQTT to TV | <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/script-mqtt-weather.png" alt="Weather card" width="260"> |
| _"Show time"_ | Send Time by MQTT to TV | <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/script-mqtt-time.png" alt="Time card" width="260"> |
| _"Calendar"_ | Send Today Calendar Events by MQTT to TV | <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/script-mqtt-calendar-event.png" alt="Calendar card" width="260"> |

> [!TIP]
> Home Assistant's own [Assist](https://www.home-assistant.io/voice_control/) works too: expose the scripts to Assist, then say "Run Send Weather by MQTT to TV", or give each script a shorter alias.
