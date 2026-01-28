### Home Assistant TV Dashboard

> [!IMPORTANT]
> This application has been tested and confirmed to work as designed on the following devices:

| Device          | Image      |
|:------------- |:------------- |
| [Chromecast with Google TV](https://www.androidpolice.com/chromecast-with-google-tv-hd-vs-4k/) | ![chromecast with google tv](images/chromecast-with-google-tv.png) |
| [Google TV Streamer (4K)](https://store.google.com/product/google_tv_streamer) | ![chromecast with google tv](images/google_tv_streamer.png) |

Users of many other devices have confirmed the application works issue free, you will have to try and please feed back on the [issues](https://github.com/nodinosaur/ha_tv_dashboard_wiki/issues) page.

 


#### Android OS level requirements:

```kotlin
minSdk = 30 (Android 11) // it will work, but such old devices have many issues (if you have Android 11 it is time to upgrade!)
targetSdk = 34 (Android 14)
```

### Download
[![Get it on Google Play](images/GetItOnGooglePlay_Badge_Web_color_English.png)](https://play.google.com/store/apps/details?id=io.homeassistant.companion.androidtv)

## Or direct APK download on the [releases page](https://github.com/nodinosaur/ha_tv_dashboard_wiki/releases/).


The official "unofficial" Home Assistant Android TV companion app that displays pop up activity notifications, can display a Home Assistant Dashboard and MQTT custom notifications.


You can use this application to display notifications from Home Assistant. An overlay with the message content will appear for a configurable amount of seconds and then disappear again. Sending images and video feeds from a security cam and custom icons are supported too. Icons are essentially the same as images (any image format supported by Android TV is supported)

The notifications are in the global scope of your Android TV device. They will be displayed regardless of which application is running.

To make the most of the application it is recommended that you have _some_ of the following integrations installed:


| Integration | Description
| :--- | :---
[Local IP](https://www.home-assistant.io/integrations/local_ip) | Useful for setting the path to images on your Home Assistant Server
[Sun](https://www.home-assistant.io/integrations/sun) | Used with [MQTT Weather script](MQTT-script-send-weather) and selecting the appropriate icons
[Generic Camera](https://www.home-assistant.io/integrations/generic) | If you have Cameras this can be useful
[Met Office](https://www.home-assistant.io/integrations/metoffice) | The app was built in the UK 🤪
[Meteorologisk institutt](https://www.home-assistant.io/integrations/met) | Optional second opinion for the weather
[London Underground](https://www.home-assistant.io/integrations/london_underground/) | The app was built in London, UK 😜
[Websocket API](https://www.home-assistant.io/integrations/websocket_api/) | for debugging & curiosity
[Local Calendar](https://www.home-assistant.io/integrations/local_calendar) | used with [MQTT Calendar event script](MQTT-script-send-today-calendar-events)
[MQTT](https://www.home-assistant.io/integrations/mqtt) | To take advantage of the additional data you can display on Home Assistant TV Dashboard has you need the MQTT integration

---


### Like what's been built? Support the project:

[![Buy Me A Coffee](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://buymeacoffee.com/hatvdash)