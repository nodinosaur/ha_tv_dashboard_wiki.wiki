## 🔌 Show the app's connection on the TV

<p align="center"><img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/script-mqtt-websocket_state.png" alt="The connection card on the TV" width="640"></p>

**For troubleshooting.** Shows whether the app's live connection to Home Assistant (its WebSocket) is up, and when its access token expires. If this card appears, Home Assistant reached the TV over MQTT; what it says tells you about the other connection. Needs [MQTT set up](HA-TV-Dashboard-configure-mqtt).

Add it in **Settings → Automations & scenes → Scripts → + Add script → Create new script**, then ⋮ → **Edit in YAML**, paste and save:

```yaml
alias: Send Websocket state by MQTT to TV
icon: mdi:connection
mode: single
sequence:
  - action: mqtt.publish
    data:
      topic: tv/dashboard/lounge_tv/command   # your TV's Base Topic, then /command
      payload: |-
        websocket:
          local: "{{ now().strftime('%H:%M:%S') }}"
```

> [!TIP]
> The **connection ring** beside the clock at the top of the app shows the same thing at a glance: select it for the details and a **Reconnect** button.
