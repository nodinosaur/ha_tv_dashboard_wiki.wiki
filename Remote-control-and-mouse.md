## 🎮 Remote control and mouse

_From version 2026.12.0 (156)._

### Moving around your dashboard: Cursor or Focus

There are two ways to use your Home Assistant dashboard with the remote. Choose one in **Settings → Dashboard → Settings → Remote control**. The change applies to the open dashboard straight away.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/settings-dashboard-remote-control.jpg" alt="Settings → Dashboard → Settings → Remote control" width="760">
</p>

**Cursor** (the default, as before)
- The D-pad moves an on-screen pointer, and OK taps whatever is under it.
- Push the pointer against an edge of the screen to scroll. It scrolls whatever is under the pointer, so Home Assistant's settings pages and long lists inside dialogs scroll too.
- Back shows the app's tabs.

**Focus**
- No pointer. The arrows move from card to card, in the direction you press, and the dashboard scrolls to keep the selected card in view. An outline in your theme's main colour (blue unless you've changed it) shows which card is selected.
- Cards that only answer a click, such as Mushroom cards, can be selected too.
- The arrows also reach the dashboard's view tabs at the top and the Home Assistant sidebar. Left and Right move into and out of the sidebar; Up and Down stay on the side you're on, and scroll the page when there's nothing more that way.
- OK selects: it runs the card's tap action, switches the view, or opens a page from the sidebar.
- In a dialog, such as a card's more-info dialog, the arrows stay inside it. A slider moves with the arrows along it.
- Back closes an open Home Assistant dialog first. With no dialog open, it shows the app's tabs.
- **Hold actions can't be done from the remote**, because Home Assistant has no key for them. Use the Cursor or a mouse for those.

The sign-in page always uses the pointer.

### Using a mouse

You can plug a USB mouse into the TV, or pair a Bluetooth one, and use it alongside the remote.

- **Click** anything in the app's own screens: Settings, the tabs, Cameras, Home Control, dialogs and Support. The control you click is selected, so the remote carries on from there.
- **Right-click is Back**, as the remote's Back button: in the app's screens, its dialogs and the Home Control panel. It does nothing on a notification; use the remote's <kbd>Back</kbd> there.
- **On the dashboard**, the mouse works as it would in a browser, in both Cursor and Focus mode, and the wheel scrolls whatever is under the pointer. Clicking the dashboard while the app's tabs are showing hides them.
- A mouse can't long-press. To delete a wallpaper you added (a long press on its card), use the remote.
- Moving the mouse over a control doesn't select it; click it.

### See also

- [Configure Dashboard](HA-TV-Dashboard-configure-dashboard)
- [Open the app from Home Assistant](Open-the-app-from-Home-Assistant)
