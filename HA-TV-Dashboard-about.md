## 🚀 Getting started

**HA TV Dashboard** is the "unofficial official" Home Assistant app for Android TV. It puts your Home Assistant dashboards on the TV, pops up notifications and live cameras over whatever you're watching, and gives you a panel to control your home from the remote.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/showcase/camera-popup.jpg" alt="A doorbell camera over a film" width="820">
</p>

### What it does

| | |
| :--- | :--- |
| 🖥️ **Dashboards** | Any Home Assistant dashboard, full screen, with the remote or a mouse. [Configure Dashboard →](HA-TV-Dashboard-configure-dashboard) |
| 🔔 **Notifications** | Messages, pictures, live cameras, weather, transit and more, over any app, sent from your automations. [Your first notification →](Mobile-Push-notification-config) |
| 🔘 **Buttons and commands** | Answer a notification with the remote, or have Home Assistant pause the film. [Buttons →](Mobile-Push-notification-actions) · [Commands →](Mobile-Push-notification-commands) |
| 🎥 **Camera wall** | Up to nine cameras at once, with sound for the one you're watching. [Camera wall →](Camera-wall) |
| 💡 **Home Control** | Lights, scenes and cameras in a panel over your film, opened with one button. [Home Control →](Home-Control) |
| 🔗 **Links** | Home Assistant can open the app at a dashboard, a camera or Home Control. [Open the app →](Open-the-app-from-Home-Assistant) |

Notifications appear over every app on the TV, whichever one is open.

### 📥 Download

[![Get it on Google Play](images/GetItOnGooglePlay_Badge_Web_color_English.png)](https://play.google.com/store/apps/details?id=io.homeassistant.companion.androidtv)

Or download the APK from the [releases page](https://github.com/nodinosaur/ha_tv_dashboard_wiki/releases/).

### Which TVs?

You need an **Android TV or Google TV with Android 11 or later**. Google Play installs the right edition for your TV:

| Edition | Android | Download | Browser for the dashboard |
| :--- | :--- | :--- | :--- |
| **Lite** | 14 and later | about 15 MB | WebView, built into Android |
| **Full** | 11 to 13 | over 500 MB | GeckoView (Firefox's engine) or WebView |

Your settings and sign-in are kept if your TV moves from one edition to the other.

> [!IMPORTANT]
> Tested and confirmed on these devices. Many others work too: tell us how yours gets on in the [issues](https://github.com/nodinosaur/ha_tv_dashboard_wiki/issues).

| Device | |
| :--- | :---: |
| [Google TV Streamer (4K)](https://store.google.com/product/google_tv_streamer) | <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/google_tv_streamer.png" alt="Google TV Streamer" height="80"> |
| [Chromecast with Google TV](https://www.androidpolice.com/chromecast-with-google-tv-hd-vs-4k/) | <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/chromecast-with-google-tv.png" alt="Chromecast with Google TV" height="80"> |
| NVIDIA Shield TV (Android 11) | |

### What you need in Home Assistant

The app registers itself with Home Assistant's **[Mobile App](https://www.home-assistant.io/integrations/mobile_app/)** integration when you sign in, the same way the phone app does. That's all you need for dashboards, notifications and Home Control.

These integrations make the examples on this wiki more useful:

| Integration | Used for |
| :--- | :--- |
| [MQTT](https://www.home-assistant.io/integrations/mqtt) | Sending notifications over MQTT, and the [MQTT scripts](HA-TV-Dashboard-configure-mqtt) |
| [Local IP](https://www.home-assistant.io/integrations/local_ip) | Building picture addresses on your Home Assistant server |
| [Generic Camera](https://www.home-assistant.io/integrations/generic) | Adding cameras that Home Assistant doesn't find by itself |
| [Sun](https://www.home-assistant.io/integrations/sun) | Day and night icons on the weather card |
| [Met Office](https://www.home-assistant.io/integrations/metoffice) or [Met.no](https://www.home-assistant.io/integrations/met) | The weather card (the app was built in the UK 🌧️) |
| [London Underground](https://www.home-assistant.io/integrations/london_underground/) | The Tube status card (and in London 🚇) |
| [Local Calendar](https://www.home-assistant.io/integrations/local_calendar) | Today's events on the calendar card |

### Next: [sign in to Home Assistant →](HA-TV-Dashboard-configure-app)

---

<p align="center">
  <b>Like what's been built?</b> Support the project:<br><br>
  <a href="https://buymeacoffee.com/hatvdash"><img src="https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png" alt="Buy Me A Coffee"></a>
</p>
