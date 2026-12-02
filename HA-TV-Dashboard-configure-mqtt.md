## 📡 MQTT

MQTT is **optional**. Notifications already reach the TV through Home Assistant's Mobile App integration. Set up MQTT if you'd like to:

- send the **information cards** (time, weather, Tube status, calendar) from the [MQTT scripts](#-ready-made-scripts), or
- see whether the TV is **online** in Home Assistant, as a connectivity sensor.

You'll need an MQTT broker, such as the [Mosquitto add-on](https://github.com/home-assistant/addons/blob/master/mosquitto/DOCS.md), and Home Assistant's [MQTT integration](https://www.home-assistant.io/integrations/mqtt).

### Set it up on the TV

1. Open **Settings → MQTT**. On the **Settings i.** tab, select **Add** under **Broker Address**.
2. Enter your broker's address, with its protocol and port, for example `http://192.168.1.10:1883`. The username and password are optional.
3. Turn on **Enable MQTT Client**.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/settings-mqtt-broker.jpg" alt="Settings → MQTT → Settings i." width="760">
</p>

Changes take effect as soon as you save them; there's no need to restart the app.

| Setting (tab) | Default | What it's for |
| :--- | :--- | :--- |
| **Base Topic** (Settings ii.) | `tv/dashboard/` and the TV's name, such as `tv/dashboard/lounge_tv`: the same name as in its notify action, `notify.mobile_app_lounge_tv` | The app listens on `<base topic>/command` and says `online` or `offline` on `<base topic>/connection`. Each TV needs its own, so you can send to one TV at a time |
| **Client Id** (Settings ii.) | `tv_dashboard_` and six letters or digits, such as `tv_dashboard_k3x9q2` | The name the TV gives the broker. Every TV on the same broker needs its own: see the note below |
| **Enable MQTT Discovery** (Discover) | off | Adds the TV to Home Assistant as a device with a **Connection** sensor. It goes offline by itself when the TV drops off the broker, unlike the [app's own sensors](Sensors-in-Home-Assistant) |
| **Discovery Base Topic** (Discover) | `homeassistant` | Home Assistant's discovery prefix; leave it unless you changed it in Home Assistant |
| **Discovery Display Name** (Discover) | The TV's name, such as `Lounge TV` | The device's name in Home Assistant |
| **EnableSSL/TLS Connection** (Version) | off | Connects on port 8883 with TLS |
| **MQTT Version** (Version) | | Match your broker |

| | |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/settings-mqtt-topics.jpg" alt="Settings ii.: Base Topic and Client Id" width="380"> | <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/settings-mqtt-discover.jpg" alt="Discover: MQTT discovery" width="380"> |
| **Settings ii.** | **Discover** |

> [!IMPORTANT]
> **More than one TV on the same broker?** Each needs its own client id, or the broker keeps dropping one of them ("session taken over"), and its own Base Topic, or they all get the same commands.
> - **Set up from 2026.12.0:** each TV gets its own id (`tv_dashboard_` and six letters or digits), a Base Topic from its name and its name as the Display Name, so there's nothing to do. Renaming the TV later doesn't change them, so your automations keep working.
> - **Set up before 2026.12.0:** a working setup keeps the old shared id, `tv_dashboard`, and topic, `tv/dashboard` (as in the screenshot above). On every TV but one, open **Settings → MQTT** and press **Reset** once under **Client Id** and **Base Topic** (Settings ii.) and **Display Name** (Discover). The TV gets its own id, and a topic and name from its name. Then change the topic in your scripts to the new one.
>
> Reset leaves a client id that's already in the new form as it is.

> [!NOTE]
> Everything below publishes to **`<base topic>/command`**, shown as `tv/dashboard/lounge_tv/command`. Use your TV's Base Topic from **Settings → MQTT → Settings ii.**: on a TV set up before 2026.12.0 that's still `tv/dashboard`, so `tv/dashboard/command`.

### Test it

In Home Assistant, open **Developer tools → Actions**, switch to YAML mode and run:

```yaml
action: mqtt.publish
data:
  topic: tv/dashboard/lounge_tv/command   # your TV's Base Topic, then /command
  payload: |-
    time:
      local: "{{ now().strftime('%H:%M') }}"
```

The time appears on the TV.

### 📜 Ready-made scripts

Each script sends one card to the TV. Add them in **Settings → Automations & scenes → Scripts → + Add script → Create new script**, then ⋮ → **Edit in YAML**.

| | Script | Shows |
| :---: | :--- | :--- |
| 🕐 | [Show Time](MQTT-script-send-time) | The time |
| 🌤️ | [Show Weather](MQTT-script-send-weather) | The temperature and conditions, with a day or night icon |
| 🚇 | [Show Tube Status](MQTT-script-send-tube) | Every London Underground line's status |
| 📅 | [Show Calendar Events](MQTT-script-send-today-calendar-events) | Your next calendar event |
| 🔌 | [Show WebSocket Status](MQTT-script-show-websocket-state) | The app's connection to Home Assistant, for troubleshooting |

Then put them on a dashboard as [buttons](Layout-MQTT-script-buttons), or say them to your [Google Assistant](Google-Assistant-Automations-Execute-script).

> [!TIP]
> **No MQTT?** The same cards can be sent as notifications, with `notif_type: weather`, `time`, `transit` or `calendar`. See [Information cards](Mobile-Push-notification-types#information-cards). The [blueprints](https://github.com/nodinosaur/ha_tv_dashboard_blueprints) import them in a couple of clicks.
