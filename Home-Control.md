## 💡 Home Control

**A panel over whatever you're watching**, to switch lights, run scenes and scripts, check a camera and see who's home, without leaving the app you're in. Press one button on your remote and it slides in; press Back and it's gone.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/showcase/home-control.jpg" alt="The Home Control panel over a film" width="820">
</p>

### How it works

Home Control uses Android's **accessibility service** to hear one button on your remote. That's all it uses it for: it can't read the screen or anything you type. You choose the button, and that button opens the panel from any app.

### 1️⃣ Turn on the accessibility service

On the TV: **Settings → Permissions → Home Control**. The page shows the three setup steps and ticks each one off as you go.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/settings-permissions-home-control.jpg" alt="Settings → Permissions → Home Control, with all three steps ticked" width="760">
</p>

Switch on the accessibility service when Android asks. On some TVs, Android sends you to its own **Settings → System → Accessibility** screen instead: find **HA TV Dashboard** there and turn it on.

> [!TIP]
> Video walkthroughs: [Android 14 and later (Chromecast with Google TV)](https://youtu.be/ymAlg9dkc6k) · [Android 11 to 13 (NVIDIA Shield)](https://www.youtube.com/watch?v=sr8db-Owwt0). The QR code on the Home Control page opens the [troubleshooting steps](https://hatvdashboard.com/troubleshooting.html#remote) on your phone.

### 2️⃣ Choose a button

On the same page, under **Trigger keys**, choose **Add a key** and press a button on your remote.

| Works well | Can't be used |
| :--- | :--- |
| ✅ Menu, Bookmark, a coloured button | ❌ Home, and app buttons such as Netflix or YouTube |

Choose a **single, double or long press**. The button's other presses do nothing, except Home and Back, which still do their usual job _(from 2026.12.0)_. So a double press of a button you use often is a good choice.

### 3️⃣ Press it

Press your button anywhere, over any app. The first time the panel opens, the last setup step is ticked.

### Using the panel

| Press | To |
| :---: | :--- |
| <kbd>◀</kbd> <kbd>▶</kbd> | Move between categories: Favorites, Lights, Cameras and so on |
| <kbd>▲</kbd> <kbd>▼</kbd> | Move through the devices |
| <kbd>OK</kbd> | Switch a device, or open it |
| <kbd>Back</kbd> | Close the panel |

- **It closes by itself** after 12 seconds, or the time you set in **Settings → Permissions → Home Control → Close the panel automatically after**.
- **The pin** at the top of the panel keeps it open until you close it.
- **Lights, Cameras and Person** are shown at first. To show others, such as Toggles (`input_boolean`), select the ⚙️ gear at the end of the row of categories.
- Cameras you hide in **Settings → Cameras → Camera wall** are hidden here too.

### 🔗 No button to choose?

If your remote's buttons can't be chosen, for example when you use your TV's own remote over HDMI-CEC, open the panel with a link instead:

```
hatvdash://homecontrol
```

Use it from a launcher button (tvQuickActions, for example) or from Home Assistant:

```yaml
action: remote.turn_on
target:
  entity_id: remote.living_room_tv
data:
  activity: hatvdash://homecontrol
```

The panel opens over whatever is playing, and the app stays in the background. The accessibility service must be on; no trigger key is needed. More in [Open the app from Home Assistant](Open-the-app-from-Home-Assistant).

### Troubleshooting

> [!NOTE]
> **Android switched it off.** After a restart or an app update, Android sometimes turns accessibility services off. HA TV Dashboard tells you once and offers to turn it back on.

> [!NOTE]
> **Holding the volume button moves one step.** On some TVs, while any app's accessibility service is watching the remote (Home Control, or Android's own Switch Access), holding Volume Up or Down changes the volume by one step only. Press it repeatedly instead. This is being looked into in [issue 46](https://github.com/nodinosaur/ha_tv_dashboard_wiki/issues/46).
