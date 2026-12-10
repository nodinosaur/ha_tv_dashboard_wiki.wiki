## 🖥️ Show your dashboard

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/showcase/dashboard.jpg" alt="A Home Assistant dashboard on the TV" width="820">
</p>

Any Home Assistant dashboard can be the **Dashboard** tab. Build it in Home Assistant as you would for a tablet, then tell the app its path.

### 1️⃣ Find your dashboard's path

Open the dashboard in a browser. The path is the part of the address after the port:

| Address in your browser | Path to enter |
| :--- | :--- |
| `http://homeassistant.local:8123/dashboard-television/0` | `/dashboard-television/0` |
| `http://192.168.1.10:8123/lovelace/living-room` | `/lovelace/living-room` |

Only the path is needed: the app already has the server's address from when you signed in. From 2026.12.0 you can paste the whole address too, and the app keeps just the path.

### 2️⃣ Add it on the TV

Open **Settings → Dashboard** and select **Add dashboard**. Give it a name and enter its path.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/settings-dashboard.jpg" alt="Settings → Dashboard" width="760">
</p>

Add as many as you like. In the list:

| Icon | Does |
| :---: | :--- |
| 👁️ | Shows this dashboard on the Dashboard tab |
| ⬆️ ⬇️ | Changes the order |
| 🗑️ | Removes it |

You can also switch dashboards from **Quick Settings**, the button at the top right of the main screen.

### 3️⃣ Hide Home Assistant's header and sidebar (kiosk mode)

On a TV the dashboard looks best full screen. Add `?kiosk` to the end of the path, for example `/dashboard-television/0?kiosk`, and install **[Kiosk Mode](https://github.com/NemesisRE/kiosk-mode)** from [HACS](https://hacs.xyz/).

<details>
<summary><b>Set up Kiosk Mode</b></summary>

1. On your computer, open the dashboard and select ✏️ **Edit dashboard**.
2. Open the ⋮ menu at the top right and choose **Raw configuration editor**.
3. Paste this at the top and **Save**:

```yaml
kiosk_mode:
  non_admin_settings:
    kiosk: true
    hide_header: true
    hide_sidebar: true
    ignore_entity_settings: true
```

`non_admin_settings` applies it only to users who aren't administrators, such as the [TV's own user](HA-TV-Dashboard-configure-app#before-you-start-a-user-for-the-tv), so you can still edit the dashboard from your computer.

</details>

### 🔍 Bigger or smaller: Style Zoom

**Settings → Dashboard → Settings → Style Zoom** sets the size of the dashboard on the TV: `0.5`, `0.75` (the default), `1.0` or `1.25`. A smaller zoom fits more cards on the screen. It's marked experimental: if your dashboard looks wrong, go back to `0.75`.

From 2026.12.0, Home Assistant's pages fill the screen when zoomed.

### 🎮 Moving around: Cursor or Focus

In **Settings → Dashboard → Settings → Remote control**, choose how the remote works on your dashboard:

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/settings-dashboard-remote-control.jpg" alt="Settings → Dashboard → Settings: Style Zoom and Remote control" width="760">
</p>

| | **Cursor** (the default) | **Focus** |
| :--- | :--- | :--- |
| The arrows | Move an on-screen pointer | Move from card to card |
| <kbd>OK</kbd> | Taps where the pointer is | Selects the card |
| Scrolling | Push the pointer against the edge | Follows the selected card |
| Hold actions | ✅ | ❌ (use a mouse) |

More in [Remote control and mouse](Remote-control-and-mouse).

### 🔗 Open a dashboard from Home Assistant

An automation can open any dashboard by its path, for example `hatvdash://dashboard/dashboard-television/0`, or with the [`command_webview`](Mobile-Push-notification-commands#command_webview-open-a-dashboard) notification command. See [Open the app from Home Assistant](Open-the-app-from-Home-Assistant).

> [!TIP]
> **A blank or stuck dashboard?** The app reloads a dashboard that doesn't appear, once. If it still hasn't appeared, it says **Home Assistant hasn't appeared**, with a **Reload** button. Before 2026.12.0 only the full edition's GeckoView did this. If it keeps happening, [send us the logs](How-to-get-logs).
>
> **"Home Assistant couldn't be loaded from this address"** _(from 2026.12.0)_: the Dashboard tab shows the address it tried, with a **Reload** button. Check that Home Assistant is running, and the dashboard's path in **Settings → Dashboard**.
