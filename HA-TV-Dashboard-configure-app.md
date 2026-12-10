## 🔑 Sign in to Home Assistant

Signing in takes three steps, and the app tells you which one you're on: **Connect**, **Sign in**, **Name this TV**.

> [!TIP]
> **Typing on a TV is slow.** Open the remote in the **Google TV app** on your phone: it shows a keyboard whenever a text field on the TV is selected.

### Before you start: a user for the TV

We suggest a Home Assistant user just for the TV, called `Television` for example. Then you can see what the TV does, and remove it on its own.

1. In Home Assistant, open **Settings → People**.
2. Select **Users** at the top, then **+ Add user**.
3. Fill in the form. Turn **Local access only** on: the TV stays at home.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/setup-user-00.png" alt="Adding a user in Home Assistant" width="380">
</p>

### Step 1 · Connect

The app searches your network for Home Assistant. This usually takes a few seconds.

- **Found it?** Select your server. It's marked _Found on your network_.
- **Not there?** Choose **Enter an address** and type Home Assistant's IP address or name, such as `192.168.1.10` or `homeassistant.local`. You can leave out `http://` and the port: the TV finds them _(from 2026.12.0)_. A full address, such as these, is used as typed:

| Example | When |
| :--- | :--- |
| `http://homeassistant.local:8123` | The usual address at home |
| `http://192.168.1.10:8123` | Use the IP address if the name doesn't work: TVs often can't find names that only your router knows |
| `https://example.duckdns.org` | A server you reach from outside your home, with a certificate |

If it can't connect, the app says why, and what to try:

| The message says | Try |
| :--- | :--- |
| Nothing answered | Check the address and the port (usually `8123`), and that the TV and Home Assistant are on the same network |
| Didn't answer in time | Is Home Assistant running? Is the port right? |
| Can't find that name | Use Home Assistant's IP address instead |
| The secure connection failed | Use `http://` if Home Assistant isn't set up for `https`. For `https`, see the note below |

> [!NOTE]
> **"The secure connection failed"** means the TV doesn't trust Home Assistant's certificate.
> - **No `https` at home?** Use `http://`, for example `http://192.168.1.10:8123`.
> - **Want `https`?** Give Home Assistant a certificate from a public authority, such as [Let's Encrypt](https://letsencrypt.org/). [Home Assistant Cloud (Nabu Casa)](https://www.nabucasa.com/) and the [DuckDNS add-on](https://github.com/home-assistant/addons/blob/master/duckdns/DOCS.md) set one up for you.
> - **A self-signed certificate** needs your own certificate authority installed on the TV. The **NVIDIA Shield** (Android 11) has no screen to install one, so a self-signed certificate can't work there.

### Step 2 · Sign in

Home Assistant's own login page opens. Sign in with the user you made for the TV. The app asks Home Assistant for its own access token; your password isn't kept. Picked the wrong server? <kbd>Back</kbd> on the login page returns to the list _(from 2026.12.0)_.

### Step 3 · Name this TV

Give the TV a name, such as `Living Room TV` or `Loft TV`, and select **Confirm**.

> [!IMPORTANT]
> **The name decides your notify action.** A TV named `Living Room TV` gets `notify.mobile_app_living_room_tv` in Home Assistant. You'll use it in every notification. Forgot it? On the TV, **Settings → Help → Notifications** shows it.

The app now appears in Home Assistant under **Settings → Devices & services → Mobile App**.

### What next?

| | |
| :--- | :--- |
| 1️⃣ | [Allow overlays](HA-TV-Dashboard-configure-overlay), so notifications can appear over other apps |
| 2️⃣ | [Add your dashboard](HA-TV-Dashboard-configure-dashboard) |
| 3️⃣ | [Send your first notification](Mobile-Push-notification-config) |
| 4️⃣ | [Set up Home Control](Home-Control) and [MQTT](HA-TV-Dashboard-configure-mqtt), if you want them |

### Tidy up the tabs

The app has three tabs: **Notifications**, **Dashboard** and **Cameras**.

- **Move between them:** press <kbd>▲</kbd> to reach the tabs, then <kbd>◀</kbd> <kbd>▶</kbd>. The tab you land on opens straight away.
- **Change their order:** hold <kbd>OK</kbd> on a tab until arrows appear beside it, move it with <kbd>◀</kbd> <kbd>▶</kbd>, then press <kbd>OK</kbd> or <kbd>Back</kbd>.
- **Hide the ones you don't use:** **Settings → App → Options → Tabs**. One tab always stays.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/settings-app-options.jpg" alt="Settings → App → Options: Allow analytics and Tabs" width="760">
</p>

### Help on the TV

| | |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/settings-help-remote.jpg" alt="Settings → Help → Remote" width="380"> | <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/settings-help-notifications.jpg" alt="Settings → Help → Notifications, showing this TV's notify action" width="380"> |

**Settings → Help** explains what the app can do and how to use it, in five tabs: Remote, Notifications, Home Control, Cameras and Automations. The examples use your own TV's notify action and dashboards, and its QR codes open the [video guides](https://www.youtube.com/@androidalliance8235) and [blueprints](https://github.com/nodinosaur/ha_tv_dashboard_blueprints) on your phone.
