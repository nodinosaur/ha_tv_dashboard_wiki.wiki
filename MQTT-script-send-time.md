## 🕐 Show the time on the TV

<p align="center"><img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/script-mqtt-time.png" alt="The time card on Google TV" width="640"></p>

A small clock card over whatever you're watching. Needs [MQTT set up](HA-TV-Dashboard-configure-mqtt).

Add it in **Settings → Automations & scenes → Scripts → + Add script → Create new script**, then ⋮ → **Edit in YAML**, paste and save:

```yaml
alias: Send Time by MQTT to TV
icon: mdi:home-clock-outline
mode: single
sequence:
  - action: mqtt.publish
    data:
      topic: tv/dashboard/lounge_tv/command   # your TV's Base Topic, then /command
      payload: |-
        time:
          local: "{{ now().strftime('%H:%M') }}"
```

### Use it

- ▶️ Put it on a dashboard as a [button](Layout-MQTT-script-buttons).
- 🗣️ Run it by voice with [Google Assistant](Google-Assistant-Automations-Execute-script).
- 🔔 No MQTT? Send the same card as a [notification](Mobile-Push-notification-types#-time).
