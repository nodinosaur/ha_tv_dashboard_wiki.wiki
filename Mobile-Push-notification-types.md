## 🖼️ Notification types

Pick the kind of card with `notif_type`. Every example here is ready to paste into **Developer tools → Actions** (YAML mode): just change `notify.mobile_app_<tv>` to [your TV's](Mobile-Push-notification-config).

| | Type | Use it for |
| :---: | :--- | :--- |
| 💬 | [Info cards](#info-cards): `info`, `alert`, `status`, `warning` | "The washing has finished", "The garage door is open" |
| 📹 | [Camera](#camera): no `notif_type`, or `stream` | The doorbell, a motion alert |
| 🖼️ | [Image](#image) | A picture: a chart, a map, a snapshot |
| 🌤️ | [Information cards](#information-cards): `weather`, `time`, `transit`, `calendar` | A glance at the weather, the Tube, your day |

Every card can also have [buttons](Mobile-Push-notification-actions), and the look of every card is set in [`config`](Mobile-Push-notification-config#reference-config).

---

### Info cards

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/showcase/notifications.jpg" alt="Three info cards over a film" width="820">
</p>

A title and a message on a card, with a coloured bar down its left side. `info`, `status`, `warning` and `alert` all use this card; the bar's colour tells them apart. See [Colours](#-colours) to choose your own.

```yaml
action: notify.mobile_app_<tv>
data:
  title: Washing machine
  message: The cycle has finished
  data:
    notif_type: info
    tag: washing
    icon: http://192.168.1.10:8123/local/tv/washing_machine_160px.png
    config:
      position: bottom-right
      duration: 60
```

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/notification-info-icon.jpg" alt="An info card with a washing machine picture: Washing machine, The cycle has finished" width="340"><br>
  <em>With an <code>icon</code>: a picture in Home Assistant's <code>/config/www/tv/</code> folder</em>
</p>

#### 🎨 Colours

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/notification-colours.jpg" alt="Four info cards on the TV: info with a blue bar, status teal, warning amber and alert red, all on dark cards" width="760"><br>
  <em>The four types with no colours set: <code>info</code> top left, <code>status</code> top right, <code>warning</code> bottom left, <code>alert</code> bottom right</em>
</p>

With no colours set, every card is dark (`#282C35`) and the bar shows how much it matters:

| `notif_type` | Bar | Use it for |
| :--- | :--- | :--- |
| `info` | 🟦 blue `#42A5F5` | Something to know: the washing is done |
| `status` | 🟩 teal `#26A69A` | How something is going: 25 minutes left |
| `warning` | 🟨 amber `#FFB300` | Something to look at soon: a door left open |
| `alert` | 🟥 red `#EF5350` | Something to act on now: a water leak |

**Choose your own** in `config`: `color` for the card and `priority_color` for the bar. Use a name (`grey`, `black`, `indigo`, `green`, `red`, `cyan`, `teal`, `amber`, `pink`) or any colour as `"#RRGGBB"`, in quotes. Set just one and the other keeps its default.

**The text looks after itself:** it's white on a dark card and black on a light one.

```yaml
action: notify.mobile_app_<tv>
data:
  title: Front door
  message: Unlocked for 5 minutes
  data:
    notif_type: warning
    config:
      color: "#FFF8E1"            # a light card: the text turns black
      priority_color: "#FF6F00"   # a deep orange bar
      position: top-right
      duration: 30
```

#### 😀 Emojis and live values

Emojis work in the title and message, and make a card easy to read from the sofa.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/notification-info-emoji.jpg" alt="An info card: Passive cooling active. Home cools passively, battery 100%, 2.49 kW" width="460">
</p>

```yaml
action: notify.mobile_app_<tv>
data:
  title: Passive cooling active
  message: Home cools passively • 🔋 100% • ⚡️ 2.49 kW
  data:
    notif_type: info
    config:
      position: bottom-right
      duration: 30
```

In an automation, fill in the numbers from your sensors. Change the two sensors to yours:

```yaml
message: >-
  Home cools passively •
  🔋 {{ states('sensor.home_battery_level') }}% •
  ⚡️ {{ states('sensor.solar_power') }} kW
```

<details>
<summary><b>An automation: tell the TV when the washing is done</b></summary>

```yaml
alias: Washing finished, tell the TV
triggers:
  - trigger: state
    entity_id: sensor.washing_machine_status
    to: finished
actions:
  - action: notify.mobile_app_<tv>
    data:
      title: Washing machine
      message: The cycle has finished
      data:
        notif_type: info
        tag: washing
        config:
          position: top-left
          duration: 60
mode: single
```

Then close it once the door is opened, with [`clear_notification`](Mobile-Push-notification-commands#clear_notification-close-a-notification) and `tag: washing`.

</details>

<details>
<summary><b>A warning that stays until you've seen it</b></summary>

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/notification-buttons.jpg" alt="A Garage notification with two buttons, Close it and Leave it" width="420">
</p>

```yaml
alias: Garage left open
triggers:
  - trigger: state
    entity_id: cover.garage_door
    to: open
    for:
      minutes: 10
actions:
  - action: notify.mobile_app_<tv>
    data:
      title: Garage
      message: The door has been open for 10 minutes
      data:
        notif_type: warning
        actions:
          - action: CLOSE_GARAGE
            title: Close it
          - action: IGNORE_GARAGE
            title: Leave it
        config:
          position: bottom-right
          duration: 60
          width: 480
mode: single
```

The buttons need an automation that waits for them: see [Notification buttons](Mobile-Push-notification-actions#waiting-for-a-button-in-an-automation).

</details>

---

### Camera

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/showcase/camera-popup.jpg" alt="A camera pop-up over a film" width="820">
</p>

Live video from a Home Assistant camera, with a title and message under it. Leave out `notif_type` (or use `stream`, which isn't kept in the notification history).

```yaml
action: notify.mobile_app_<tv>
data:
  title: Front door
  message: Someone's at the door
  data:
    entity_id: camera.front_door
    camera_name: Front door
    video: hls
    config:
      position: top-right
      width: 480
      duration: 20
```

| Param | What it does |
| :--- | :--- |
| `video: hls` | Live video from Home Assistant. The most reliable choice. An `rtsp://…` address works on many TVs too |
| `image` | A picture to show while the video starts, or instead of it. Without one, the app takes one from the camera |
| `icon` | A small icon beside the text, such as a [doorbell](Graphical-assets) |
| `width` | `480` makes it twice as big |
| `show_frame: false` | No border round the video |
| `audio: true` | Play the camera's [sound](Camera-sound) |

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/showcase/camera-popup-large.jpg" alt="A large camera pop-up over a film" width="640"><br>
  <em><code>width: 480</code></em>
</p>

Full automations: [Camera snapshot](Mobile-Push-notification-camera-snapshot-example-automation) · [Nest doorbell, person detected](Mobile-Push-notification-Detect-person).

---

### Image

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/notification-image.jpg" alt="A camera picture at the bottom left of the TV" width="760">
</p>

A picture on its own, such as a weather map, a chart or a camera snapshot. `message` can be empty.

```yaml
action: notify.mobile_app_<tv>
data:
  message: ""
  data:
    notif_type: image
    image: http://192.168.1.10:8123/local/weather/rain_radar.png
    config:
      position: bottom-left
      duration: 30
      transparency: 4
```

> [!TIP]
> **A camera's picture right now:** use `http://<your-home-assistant>:8123/api/camera_proxy/camera.front_door`. The app signs in to Home Assistant for it, so it works without a token in the address. It can take a few seconds to appear.
>
> Files in your Home Assistant `config/www` folder are served at `http://<your-home-assistant>:8123/local/…`. Save a snapshot there with `camera.snapshot`, then send its address.

---

### Information cards

Ready-made cards that read your Home Assistant sensors. They're also available over [MQTT](HA-TV-Dashboard-configure-mqtt), and as [blueprints](https://github.com/nodinosaur/ha_tv_dashboard_blueprints) you can import in a couple of clicks.

#### 🌤️ Weather

<p align="center"><img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/notification-weather.jpg" alt="The weather card at the bottom right, over the app's Notifications tab" width="760"></p>

Change `weather.home` to your weather entity, such as `weather.forecast_home`.

```yaml
action: notify.mobile_app_<tv>
data:
  title: Weather
  message: Weather
  data:
    notif_type: weather
    weather:
      temperature: "{{ state_attr('weather.home', 'temperature') }}"
      temperature_unit: "{{ state_attr('weather.home', 'temperature_unit') }}"
      conditions: "{{ states('weather.home') | replace('-', ' ') | title }}"
      state: "{{ states('weather.home') }}"
      sun: "{{ states('sun.sun') }}"
      time: "{{ now().strftime('%H:%M') }}"
```

#### 🕐 Time

<p align="center"><img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/script-mqtt-time.png" alt="The time card on Google TV" width="560"></p>

```yaml
action: notify.mobile_app_<tv>
data:
  title: Time
  message: Time
  data:
    notif_type: time
    time:
      local: "{{ now().strftime('%H:%M') }}"
```

#### 🚇 Transit

<p align="center"><img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/showcase/transit.jpg" alt="The Tube status card over a film" width="820"></p>

One row per line, each with its colour and status. `group` adds one row for "all the others".

```yaml
action: notify.mobile_app_<tv>
data:
  title: Tube
  message: Tube
  data:
    notif_type: transit
    transit:
      group:
        label: All other lines
        hex_color: "#0618A1"
        status: Good Service
      status:
        - label: Central
          hex_color: "#CA392D"
          status: "{{ states('sensor.central') }}"
        - label: Victoria
          hex_color: "#0091C6"
          status: "{{ states('sensor.victoria') }}"
```

The [Tube status script](MQTT-script-send-tube) has every London Underground line and colour.

#### 📅 Calendar

<p align="center"><img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/script-mqtt-calendar-event.png" alt="The calendar card on Google TV" width="560"></p>

Your calendar's next event. Change `calendar.home` to yours.

```yaml
action: notify.mobile_app_<tv>
data:
  title: Calendar
  message: Calendar
  data:
    notif_type: calendar
    calendar:
      message: "{{ state_attr('calendar.home', 'message') }}"
      description: "{{ state_attr('calendar.home', 'description') }}"
      start_time: "{{ state_attr('calendar.home', 'start_time') }}"
```
