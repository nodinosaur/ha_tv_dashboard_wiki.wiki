## 📹 Camera feeds

If a camera plays slowly, or not at all, you can give it its own stream. The app then plays that stream for the camera instead of the one Home Assistant gives it, on the **Cameras** screen, on the [camera wall](Camera-wall) and in [Home Control](Home-Control).

Typical reasons:
- Home Assistant's stream takes several seconds to start, or lags behind.
- The camera has a faster stream of its own, such as RTSP.
- You already run [go2rtc](https://github.com/AlexxIT/go2rtc) and want the TV to use it.

### Add a feed

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/settings-cameras-feeds.jpg" alt="Settings → Cameras → Feeds" width="760">
</p>

1. Open **Settings → Cameras → Feeds**.
2. Select **Add camera feed**.
3. Fill in the fields and select **Confirm**.

| Field | What to enter |
| :--- | :--- |
| **Entity ID** | The camera's entity ID in Home Assistant, such as `camera.front_door`. Required |
| **Feed Path** | The stream's address. Required. See the examples below |
| **Thumbnail Path** | Optional. The address of a still picture, shown on tiles that aren't playing live |
| **RTSP Mode** | Optional. `tcp` or `udp`, for an `rtsp://` address only |
| **Aspect Ratio** | Optional. Leave it empty |

The feed takes over for that camera straight away. To change a feed, remove it with the 🗑 button and add it again. To go back to Home Assistant's stream, just remove it.

> [!NOTE]
> The entity ID must be a camera Home Assistant already has. The feed replaces that camera's stream; it doesn't add a new camera.

### Addresses that work

| You enter | The app plays |
| :--- | :--- |
| `rtsp://192.168.1.20:554/stream1` | RTSP, straight from the camera |
| `http://192.168.1.10:1984/webrtc.html?src=front_door&media=video` | go2rtc's WebRTC page |
| `http://192.168.1.10:1984/api/stream.m3u8?src=front_door` | go2rtc's HLS stream (any `.m3u8` address) |
| An address ending in `.mpd` | DASH |
| An address ending in `.mp4`, `.webm` or `.mov` | A video file |
| `hls` | Home Assistant's own HLS stream (see below) |

Replace the IP addresses, port and names with your own. Look up your camera's RTSP address in its manual or app; for go2rtc, `src` is the stream's name in your go2rtc config.

### Home Assistant's WebRTC and feeds

From release 2026.12.1, a camera that Home Assistant offers over WebRTC plays over WebRTC in the app, and the rest play HLS. A camera with a feed always plays its feed instead.

To keep a camera on Home Assistant's HLS stream, for example if WebRTC doesn't suit it, add a feed with `hls` as its **Feed Path**.

### Notifications

A [notification](Mobile-Push-notification-types) showing a camera that has a feed plays Home Assistant's HLS stream for it, not the feed. To show a feed's stream in a notification, put its address in the notification's `video`.

### Still not playing?

- Check the address in VLC on a computer on the same network as the TV.
- An `rtsp://` address that plays in VLC but not on the TV: set **RTSP Mode** to `tcp`.
- See [How to get logs](How-to-get-logs) and [How to report issues](How-to-report-issues).
