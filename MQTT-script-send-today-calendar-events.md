## 📅 Show your next calendar event on the TV

<p align="center"><img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/script-mqtt-calendar-event.png" alt="The calendar card on Google TV" width="640"></p>

Shows your calendar's next event: its time, title and description. Needs [MQTT set up](HA-TV-Dashboard-configure-mqtt) and a calendar in Home Assistant, such as [Local Calendar](https://www.home-assistant.io/integrations/local_calendar) or Google Calendar.

Add it in **Settings → Automations & scenes → Scripts → + Add script → Create new script**, then ⋮ → **Edit in YAML**. Change `calendar.local` to your calendar, then save:

```yaml
alias: Send Today Calendar Events by MQTT to TV
icon: mdi:calendar-arrow-right
mode: single
sequence:
  - action: mqtt.publish
    data:
      topic: tv/dashboard/lounge_tv/command   # your TV's Base Topic, then /command
      payload: |-
        calendar:
          message: "{{ state_attr('calendar.local', 'message') }}"
          description: "{{ state_attr('calendar.local', 'description') }}"
          start_time: "{{ state_attr('calendar.local', 'start_time') }}"
```

### Use it

- ⏰ Run it every morning: an automation with a `time` trigger at `07:30` and the action `script.send_today_calendar_events_by_mqtt_to_tv`.
- ▶️ Put it on a dashboard as a [button](Layout-MQTT-script-buttons), or say it to [Google Assistant](Google-Assistant-Automations-Execute-script).
- 🔔 No MQTT? Send the same card as a [notification](Mobile-Push-notification-types#-calendar).
