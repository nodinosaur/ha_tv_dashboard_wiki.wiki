### Configure Dashboard links

Navigate to settings.

![Step one](images/setup-overlay-01.png)

Navigated to `Dashboard` and `Add Dashboard`.

![Select Home Assistant Instance](images/add-dashboard-01.png)

Enter a name for the Dashboard and the path. 
Do not enter the host address IP as this is set during first run configuration.
Repeat this for any other Dashboards you wish to add.

![Select Home Assistant Instance](images/add-dashboard-02.png)

Only one Dashboard is available in the main navigation. But you can add more than one Dashboard address. Select which one you want to use from the available list.

![Select Home Assistant Instance](images/add-dashboard-03.png)

### Remote control: Cursor or Focus

From version 2026.12.0, you can move around your dashboard without the on-screen pointer. In `Settings` → `Dashboard` → `Settings`, set `Remote control` to `Focus`, and the arrows move from card to card. `Cursor` stays the default. See [Remote control and mouse](Remote-control-and-mouse).

### Opening a dashboard from Home Assistant

From version 2026.12.0, an automation can open any dashboard in the app by its path. See [Open the app from Home Assistant](Open-the-app-from-Home-Assistant).

### Kiosk mode
It is recommended that you configure your TV dashboard to use [Kiosk Mode](https://github.com/NemesisRE/kiosk-mode/blob/master/README.md) which can be installed via [HACS](https://hacs.xyz/).
Once installed then:
- On your computer, go to the dashboard, 
- Press the pencil icon (edit), 
- Press the overflow menu (_the three dots on the top right_), 
- Then choose `Raw configutation editor`
- Paste the follow at the top of the configuration:
```
kiosk_mode:
  non_admin_settings:
    kiosk: true
    hide_header: true
    hide_sidebar: true
    ignore_entity_settings: true
```
- save the changes
- when adding you dashboard path append `?kiosk` to the end, so for example:
  - `dashboard-television/0` 
  becomes 
  - `dashboard-television/0?kiosk`
