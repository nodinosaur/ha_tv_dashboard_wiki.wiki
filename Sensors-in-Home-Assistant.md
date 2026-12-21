## 📊 Sensors in Home Assistant

_From version 2026.3.2._

When you sign in, the TV joins Home Assistant as a device, just like a phone with the companion app. It reports eight sensors you can show on a dashboard or use in automations: whether the app is connected, whether the screen is on, which network it's on, and more.

There's nothing to set up. To see them, go to **Settings → Devices & services → Mobile App** in Home Assistant and select your TV.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/ha/device-sensors.jpg" alt="A TV's device page in Home Assistant: App Version, Connection State, Connectivity, Free Storage, Last Connected, Network Type and Screen" width="360">
</p>

### The sensors

The entity ids start with your TV's name, the same name as its notify action. For a TV whose action is `notify.mobile_app_lounge_tv`:

| Sensor | Entity | Shows |
| :--- | :--- | :--- |
| **Connectivity** | `binary_sensor.lounge_tv_connectivity` | `Connected` while the app is connected to Home Assistant, `Disconnected` when it isn't |
| **Connection State** | `sensor.lounge_tv_connection_state` | The connection in detail: `Authenticated` when all is well, or `Connecting`, `Closed`, `ConnectionFailure`, `AuthInvalid` and so on. The same as the connection ring at the top of the app |
| **Last Connected** | `sensor.lounge_tv_last_connected` | When the app last connected to Home Assistant |
| **App Version** | `sensor.lounge_tv_app_version` | The app's version and build number |
| **Screen** | `binary_sensor.lounge_tv_screen` | `On` while the TV is on, `Off` when it's in standby. It stays `On` while the screensaver shows |
| **Ambient Mode** | `binary_sensor.lounge_tv_ambient_mode` | `On` while the TV shows its screensaver, `Off` otherwise and in standby. `Unknown` after the app starts, until the screensaver or the screen next changes _(from 2026.12.2)_ |
| **Network Type** | `sensor.lounge_tv_network_type` | `WiFi` or `Ethernet` |
| **Free Storage** | `sensor.lounge_tv_free_storage` | The TV's free space, in MB |

> [!TIP]
> Not sure of an entity id? Select the sensor on the TV's device page, then the ⚙️ cog: the id is under **Entity ID**.

### When they update

The TV sends all eight together whenever:
- the app connects to Home Assistant, or loses its connection,
- the screen turns on or off,
- the screensaver starts or stops, or
- the network changes, for example from WiFi to Ethernet.

There's no timer, so **Free Storage** can be a while out of date. To get fresh values now, send the TV [`command_update_sensors`](Mobile-Push-notification-commands#command_update_sensors-update-the-tvs-sensors) _(from 2026.12.0)_.

> [!IMPORTANT]
> **A TV that's unplugged or off the network can't say so.** Its sensors keep the last values they sent, so **Connectivity** can still say `Connected`. For an online sensor you can rely on, set up [MQTT discovery](HA-TV-Dashboard-configure-mqtt): its **Connection** sensor goes offline by itself when the TV drops off the broker.

### Use them in automations

#### Turn on a lamp when the TV comes on

```yaml
alias: TV on, lamp on
triggers:
  - trigger: state
    entity_id: binary_sensor.lounge_tv_screen
    from: "off"
    to: "on"
conditions:
  - condition: sun
    after: sunset
actions:
  - action: light.turn_on
    target:
      entity_id: light.lounge_lamp
mode: single
```

#### Tell your phone when the app has lost Home Assistant

The TV is on, but the app can't reach Home Assistant, so notifications won't appear on it.

```yaml
alias: TV app disconnected
triggers:
  - trigger: state
    entity_id: binary_sensor.lounge_tv_connectivity
    to: "off"
    for:
      minutes: 5
conditions:
  - condition: state
    entity_id: binary_sensor.lounge_tv_screen
    state: "on"
actions:
  - action: notify.mobile_app_<your_phone>
    data:
      title: Lounge TV
      message: >-
        HA TV Dashboard lost its connection to Home Assistant:
        {{ states('sensor.lounge_tv_connection_state') }}
mode: single
```

#### See which TVs need updating

An **Entities** card with each TV's **App Version** shows at a glance which TVs are on the latest release:

```yaml
type: entities
title: TV app versions
entities:
  - entity: sensor.lounge_tv_app_version
    name: Lounge
  - entity: sensor.loft_tv_app_version
    name: Loft
```

### See also

- [Notification commands](Mobile-Push-notification-commands): `command_update_sensors` and the others
- [MQTT](HA-TV-Dashboard-configure-mqtt): the **Connection** sensor
- [Show the app's connection on the TV](MQTT-script-show-websocket-state)
