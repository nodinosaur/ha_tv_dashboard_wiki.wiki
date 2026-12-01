### Best practices
**Create a new user** for the HA TV Dashboard, a suggestion might be calling it `Television`

**How do I do this?**
- Open Home Assistant `Settings`
- Scroll down and select `People`
- Click on `Users` in the top tab bar
- Tap `+ ADD USER`
- Fill out the form
  - You can set `Local access only` to `on` as this app is not portable

![Step one](images/setup-user-00.png)

### Launching the app and first Run configuration

The app should automatically detect any Home Assistant instances that are on the same network as your Android TV device, in this example there are two.

![Step one](images/setup-connect-01.png)

Navigate to select the instance you wish to use.

![Step two](images/setup-connect-02.png)

![Step three](images/setup-connect-03.png)




If the server is not shown, then you can enter the Home Assistant address:

![Step five](images/setup-connect-04.png)

![Step six](images/setup-connect-05.png)

Once the Home Assistant instance has been selected you will be asked to ender your login credentials so that HA TV Dashboard can request an access token.

![Step four](images/setup-connect-06.png)

If everything has gone OK, you will see a confirmation screen.

![Step seven](images/setup-connect-07.png)

Name the Android TV device. i.e. LoungeTV, LoftTV

![Step eight](images/setup-connect-08.png)

From here you will be taken to the app home screen.

Next you need to configure:
* [Configure Overlay Permission](HA-TV-Dashboard-configure-overlay)
* [Configure MQTT](HA-TV-Dashboard-configure-mqtt)
* [Configure Dashboard](HA-TV-Dashboard-configure-dashboard)

### Hiding tabs

From version 2026.12.0, you can hide any of the app's tabs (Notifications, Dashboard, Cameras) in `Settings` → `App` → `Options` → `Tabs`. One tab always stays. A hidden tab keeps its place, so it comes back where it was.

### Help on the TV

`Settings` → `Help` explains what the app can do and how to use it, with examples for your TV, such as its notify action and links to your dashboards.
