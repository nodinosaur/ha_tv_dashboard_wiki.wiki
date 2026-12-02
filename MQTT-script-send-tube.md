## 🚇 Show the Tube status on the TV

<p align="center"><img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/showcase/transit.jpg" alt="The Tube status card over a film" width="820"></p>

Every London Underground line you choose, in its own colour, with its status. Needs [MQTT set up](HA-TV-Dashboard-configure-mqtt) and the **[London Underground](https://www.home-assistant.io/integrations/london_underground/)** integration.

### 1️⃣ Add the London Underground sensors

Add the lines you want to `configuration.yaml`, then restart Home Assistant:

```yaml
# https://www.home-assistant.io/integrations/london_underground/
sensor:
  - platform: london_underground
    line:
      - Bakerloo
      - Central
      - Circle
      - District
      - DLR
      - Elizabeth line
      - Hammersmith & City
      - Jubilee
      - London Overground
      - Metropolitan
      - Northern
      - Piccadilly
      - Victoria
      - Waterloo & City
```

> [!NOTE]
> If your Home Assistant version lets you add London Underground in **Settings → Devices & services**, do that instead: the sensors are the same.

### 2️⃣ Add the script

Add it in **Settings → Automations & scenes → Scripts → + Add script → Create new script**, then ⋮ → **Edit in YAML**, paste and save. Remove the lines you don't use.

```yaml
alias: Send Transit by MQTT to TV
icon: mdi:subway-variant
mode: single
sequence:
  - action: mqtt.publish
    data:
      topic: tv/dashboard/lounge_tv/command   # your TV's Base Topic, then /command
      payload: |
        transit:
          group:
            label: All other lines
            hex_color: "#0618A1"
            status: Good Service
          status:
            - label: Bakerloo
              hex_color: "#9E5820"
              status: "{{ state_translated('sensor.bakerloo') }}"
            - label: Central
              hex_color: "#CA392D"
              status: "{{ state_translated('sensor.central') }}"
            - label: Circle
              hex_color: "#FBCE20"
              status: "{{ state_translated('sensor.circle') }}"
            - label: District
              hex_color: "#007A3D"
              status: "{{ state_translated('sensor.district') }}"
            - label: DLR
              hex_color: "#00A79F"
              status: "{{ state_translated('sensor.dlr') }}"
            - label: Elizabeth line
              hex_color: "#5B3B99"
              status: "{{ state_translated('sensor.elizabeth_line') }}"
            - label: Hammersmith & City
              hex_color: "#E77D96"
              status: "{{ state_translated('sensor.hammersmith_city') }}"
            - label: Jubilee
              hex_color: "#8C9293"
              status: "{{ state_translated('sensor.jubilee') }}"
            - label: London Overground
              hex_color: "#E6782F"
              status: "{{ state_translated('sensor.london_overground') }}"
            - label: Metropolitan
              hex_color: "#83064F"
              status: "{{ state_translated('sensor.metropolitan') }}"
            - label: Northern
              hex_color: "#1A1919"
              status: "{{ state_translated('sensor.northern') }}"
            - label: Piccadilly
              hex_color: "#0618A1"
              status: "{{ state_translated('sensor.piccadilly') }}"
            - label: Victoria
              hex_color: "#0091C6"
              status: "{{ state_translated('sensor.victoria') }}"
            - label: Waterloo & City
              hex_color: "#8CCEBE"
              status: "{{ state_translated('sensor.waterloo_city') }}"
```

`group` adds one row at the end for "all the others". Leave it out if you list every line.

<details>
<summary><b>Line colours</b></summary>

| Line | Colour | Sensor |
| :--- | :--- | :--- |
| Bakerloo | `#9E5820` | `sensor.bakerloo` |
| Central | `#CA392D` | `sensor.central` |
| Circle | `#FBCE20` | `sensor.circle` |
| District | `#007A3D` | `sensor.district` |
| DLR | `#00A79F` | `sensor.dlr` |
| Elizabeth line | `#5B3B99` | `sensor.elizabeth_line` |
| Hammersmith & City | `#E77D96` | `sensor.hammersmith_city` |
| Jubilee | `#8C9293` | `sensor.jubilee` |
| London Overground | `#E6782F` | `sensor.london_overground` |
| Metropolitan | `#83064F` | `sensor.metropolitan` |
| Northern | `#1A1919` | `sensor.northern` |
| Piccadilly | `#0618A1` | `sensor.piccadilly` |
| Victoria | `#0091C6` | `sensor.victoria` |
| Waterloo & City | `#8CCEBE` | `sensor.waterloo_city` |

</details>

### Use it

- 🌅 Run it on weekday mornings: an automation with a `time` trigger at `07:45`, a `time` condition for Monday to Friday, and the action `script.send_transit_by_mqtt_to_tv`.
- ▶️ Put it on a dashboard as a [button](Layout-MQTT-script-buttons), or say it to [Google Assistant](Google-Assistant-Automations-Execute-script).
- 🔔 No MQTT? Send the same card as a [notification](Mobile-Push-notification-types#-transit), or import the **Transit Status to TV** [blueprint](https://github.com/nodinosaur/ha_tv_dashboard_blueprints).
