## 🎥 Camera wall

The **Cameras** tab shows up to nine of your Home Assistant cameras at once. The layout follows the count: four cameras make a 2×2 grid, up to nine make 3×3.

### Build your wall

1. Open the **Cameras** tab.
2. Select a camera in the list on the left to add it to the wall. The wall remembers your cameras, in order, for next time. You can also add them in **Settings → Cameras → Camera wall → Add camera**.
3. **Full screen** shows only the wall. **Remove last** takes off the camera you added last.

### Look closer

| Press | To |
| :---: | :--- |
| <kbd>OK</kbd> on a tile | Fill the screen with that camera |
| <kbd>▼</kbd> on that camera | Reach the 🔊 speaker button, to turn its [sound](Camera-sound) on or off |
| <kbd>Back</kbd> | Back to the wall, then out of full screen |

### Live or picture

Some tiles play live video; the rest show a picture that refreshes every 10 seconds. Set how many play live in **Settings → Cameras → Camera wall → Live tiles**.

> [!TIP]
> **Tiles stay black?** Your TV may not be able to play that many videos at once. The app warns you when it hits the TV's limit; lower **Live tiles** until they all play.

### Settings → Cameras → Camera wall

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/settings-cameras-wall.jpg" alt="Settings → Cameras → Camera wall" width="760">
</p>

| Setting | What it does |
| :--- | :--- |
| **The list of cameras** | **Add camera**, **Move up**, **Move down** and **Remove** set what's on the wall, in order |
| **Live tiles** | How many tiles play live video |
| **Open Cameras in full screen** | Start in full screen every time |
| **Hidden cameras** | Cameras you never want to see. They leave the Cameras tab, the wall and [Home Control](Home-Control), and stay in Home Assistant |
| **Sound** | A switch and a volume for each camera. See [Camera sound](Camera-sound) |

### How cameras play

From release 157, a camera that Home Assistant offers over WebRTC plays over WebRTC: on the wall, full screen, in [Home Control](Home-Control) and in camera notifications sent with `video: hls`. Any other camera plays Home Assistant's HLS stream, as before. If WebRTC can't start, the camera switches to HLS by itself.

To keep a camera on HLS, give it the feed `hls` in **Settings → Cameras → Feeds**.

### A camera that plays slowly, or not at all?

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/settings-cameras-feeds.jpg" alt="Settings → Cameras → Feeds" width="760">
</p>

**Settings → Cameras → Feeds** lets you give a camera its own stream address, such as an RTSP address from the camera itself or a [go2rtc](https://github.com/AlexxIT/go2rtc) link, when Home Assistant's stream is slow or doesn't play.

### Open a camera from Home Assistant

`hatvdash://cameras/camera.front_door` opens that camera, full screen. See [Open the app from Home Assistant](Open-the-app-from-Home-Assistant).

### Hide the Cameras tab

Don't use it? Hide it in **Settings → App → Options → Tabs**. Cameras still work in Home Control and in notifications.
