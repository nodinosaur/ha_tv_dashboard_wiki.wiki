## 🔊 Camera sound

_From version 2026.12.0 (156)._

<p align="center"><img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/showcase/camera-popup-large.jpg" alt="A large camera pop-up over a film" width="820"></p>

You can hear a camera on the TV, for example a camera in a baby's room, while the other cameras stay silent. Sound is off for every camera until you turn it on.

### One camera at a time

Only a camera shown on its own is heard:
- a camera you selected on the camera wall to fill the screen, or
- the only camera on the wall.

A wall of several cameras is always silent, even in full screen.

Sound stops when you press Back, leave Cameras, press Home, open another app, or the screensaver starts. While a camera is heard, other apps' sound is turned down rather than playing over it.

The remote's volume buttons still change the TV's own volume.

### Turn on sound for a camera

**From the camera:** select a camera so it fills the screen, then press Down to reach the speaker button at its bottom right. Press OK to turn its sound on or off. A crossed-out speaker means the camera is silent. Press Up to go back to the camera.

**In Settings:** go to **Settings → Cameras → Camera wall** and scroll to `Sound` at the end. Each camera has its own switch. When a camera's sound is on, choose its volume under the switch: 20%, 40%, 60%, 80% or 100%. This is the camera's own level; 100% leaves it to the TV's volume.


<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/settings-cameras-sound.jpg" alt="Settings → Cameras → Camera wall → Sound, with a camera on and its volume choices" width="760">
</p>

Hidden cameras aren't listed. The cameras in Home Control are always silent.

> [!TIP]
> Some cameras send a single microphone on one side of a stereo stream, so you'd only hear them from the left speaker. HA TV Dashboard spots this and plays them from both speakers.

### Sound in a camera notification

A camera notification is silent unless you ask for sound in its `config`:

| Param | Values | Default |
| :---- | :----- | :------ |
| `audio` | `true` to play the camera's sound. Write it without quotes: `"true"` stays silent | silent |
| `volume` | The camera's level, `0` to `100`. Not the TV's own volume | `100` |

Sound works on camera notifications only (`notif_type: stream`, or no `notif_type`), not on `info` or `image`.

```yaml
action: notify.mobile_app_<tv>
data:
  title: Front door
  message: Someone is at the door
  data:
    notif_type: stream
    video: hls
    entity_id: camera.front_door
    config:
      audio: true
      volume: 40
      duration: 20
```

While the notification is heard, other apps' sound is turned down. If a camera on the Cameras screen was being heard, it goes quiet while the notification shows and comes back after. The newest sound always wins.

### Example: a baby monitor

1. On the TV, in **Settings → Cameras → Camera wall → Sound**, turn on the nursery camera and pick a volume. Now, whenever you open that camera on its own, you hear it.
2. To hear it without opening Cameras, send a camera notification with sound when the room gets noisy. This example uses a sound sensor, `binary_sensor.nursery_sound`; use whatever your camera or a microphone integration gives you.

```yaml
alias: Nursery, show and play on the TV
triggers:
  - trigger: state
    entity_id: binary_sensor.nursery_sound
    to: "on"
actions:
  - action: notify.mobile_app_<tv>
    data:
      title: Nursery
      message: The baby is awake
      data:
        notif_type: stream
        video: hls
        entity_id: camera.nursery
        tag: nursery
        config:
          audio: true
          volume: 60
          duration: 60
          position: top-right
mode: single
```

To close it early when the room is quiet again, send `clear_notification` with `tag: nursery` (see [Notification commands](Mobile-Push-notification-commands#clear_notification-close-a-notification)).

### See also

- [Notification types](Mobile-Push-notification-types)
- [Notification buttons and click to open](Mobile-Push-notification-actions)
