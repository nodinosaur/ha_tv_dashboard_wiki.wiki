## ✨ What's new in 2026.12.0

_Release 156, December 2026. The full list is on the TV in **Settings → About → What's new**._

### 🔔 Notifications that do more

| | |
| :--- | :--- |
| ✉️ **Just a title and message** | That's all a notification needs now: it shows as an info card. `config` is still how you change the look. [Your first notification →](Mobile-Push-notification-config) |
| 🔘 **Buttons** | Up to three buttons on a notification. OK presses one, and Home Assistant gets the same event a phone sends, so one automation works on both. [Notification buttons →](Mobile-Push-notification-actions) |
| 👉 **Click to open** | OK on a camera notification opens that camera, or a dashboard, in the app. [Click to open →](Mobile-Push-notification-actions#click-to-open-clickaction) |
| 🎬 **Commands** | Open an app, pause the film, set the volume, open a dashboard, close a notification or update the sensors, with nothing shown on screen. The same commands as the Home Assistant companion app. [Notification commands →](Mobile-Push-notification-commands) |
| 🔊 **Sound** | A camera notification can play the camera's sound. Off unless you ask for it. [Camera sound →](Camera-sound) |
| 🖼️ **Pictures** | A camera notification sent without a picture shows one from the camera. |

### 📹 Cameras you can hear

Turn on sound for any camera. The camera shown on its own is heard, at its own volume; the wall stays silent. [Camera sound →](Camera-sound)

### 🔗 Open the app from Home Assistant

Links such as `hatvdash://dashboard/<path>`, `hatvdash://cameras/<camera>` and `hatvdash://homecontrol` open the app right where you want it, from an automation. [Open the app from Home Assistant →](Open-the-app-from-Home-Assistant)

### 🎮 Remote control and mouse

- **Focus mode** for the dashboard: the arrows move from card to card, and OK selects. `Cursor` stays the default.
- **A mouse** can click everywhere in the app; right-click is Back, in dialogs and Home Control too.

[Remote control and mouse →](Remote-control-and-mouse)

### 🎨 A new look, and more

- Refreshed Settings, top bar, dialogs and sign-in screens, with the official Home Assistant logo.
- **Settings → Help**: five tabs on what the app can do, with examples for your TV and QR codes to the [video guides](https://www.youtube.com/@androidalliance8235) and [blueprints](https://github.com/nodinosaur/ha_tv_dashboard_blueprints).
- **Hide any tab** you don't use: Settings → App → Options → Tabs.
- **Clearer certificate errors**: when a secure connection fails, the app says to use `http://`, or a certificate from a public authority such as Let's Encrypt. A certificate authority you installed on the TV is now trusted too, on TVs that let you install one.
- A clearer message when a typed address can't be reached, saying what went wrong and what to try.
- **Paste a dashboard's whole address** in Settings → Dashboard: the app keeps just the path. If a dashboard can't be loaded, the Dashboard tab says so, with a Reload button, instead of spinning. [Configure Dashboard →](HA-TV-Dashboard-configure-dashboard)
- **MQTT with more than one TV**: each new setup gets its own client id, and a Base Topic and Display Name from the TV's name. TVs set up earlier keep theirs; Reset gives them their own. [MQTT →](HA-TV-Dashboard-configure-mqtt)

### 🐞 Fixes

- The dashboard no longer shows "Unable to connect" after the TV is left idle for half an hour.
- The pointer scrolls whatever is under it at the screen's edge, such as Home Assistant's settings pages.
- MQTT settings take effect as soon as they're saved.
- Quick Settings scrolls, and focus no longer gets lost at the edges of the Settings menu.
