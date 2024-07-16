### Send (notify) Tube Status to TV


![Select Home Assistant Instance](images/script-mqtt-tube-status.png)

Ensure you have added the `london_underground` sensor to the `configuration`

```yaml
####################################################
#                                                  #
#                LONDON UNDERGROUND                #
#                                                  #
####################################################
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

To add this create a new script, navigate as follows:

`Settings` → `Automations & Scenes` → `Scripts` → `+ Add Script` → `Create new script` → `Overflow menu (3 dots)` → `Edit in YAML`

and paste the following and save:

```yaml
alias: Send Transit by MQTT to TV
sequence:
  - service: mqtt.publish
    data:
      qos: 0
      retain: false
      topic: tv/dashboard/command
      payload_template: |
        transit:
          group:    
            label: All other lines
            hex_color: "#0618A1"
            status: Good Service
          status:
            - label: Bakerloo
              hex_color: "#9E5820"
              status: {{ state_translated("sensor.bakerloo") }}
            - label: Central
              hex_color: "#CA392D"
              status: {{ state_translated("sensor.central") }}
            - label: Circle
              hex_color: "#FBCE20"
              status: {{ state_translated("sensor.circle") }}
            - label: District
              hex_color: "#007A3D"
              status: {{ state_translated("sensor.district") }}
            - label: DLR
              hex_color: "#00A79F"
              status: {{ state_translated("sensor.dlr") }}
            - label: Elizabeth line
              hex_color: "#5B3B99"
              status: {{ state_translated("sensor.elizabeth_line") }}
            - label: Hammersmith & City
              hex_color: "#E77D96"
              status: {{ state_translated("sensor.hammersmith_city") }}
            - label: Jubilee
              hex_color: "#8C9293"
              status: {{ state_translated("sensor.jubilee") }}
            - label: London Overground
              hex_color: "#E6782F"
              status: {{ state_translated("sensor.london_overground") }}
            - label: Metropolitan
              hex_color: "#83064F"
              status: {{ state_translated("sensor.metropolitan") }}
            - label: Northern
              hex_color: "#1A1919"
              status: {{ state_translated("sensor.northern") }}
            - label: Piccadilly
              hex_color: "#0618A1"
              status: {{ state_translated("sensor.piccadilly") }}
            - label: Victoria
              hex_color: "#0091C6"
              status: {{ state_translated("sensor.victoria") }}
            - label: Waterloo & City
              hex_color: "#8CCEBE"
              status: {{ state_translated("sensor.waterloo_city") }}
mode: single
icon: hass:subway-variant
```

Remove any Tube lines you may not be interested in.

#### Additional info:
- Call the script from a button as shown [here](layout-MQTT-script-buttons)
- Add voice functionality as shown [here](Google-Assistant-Automations-Execute-script)