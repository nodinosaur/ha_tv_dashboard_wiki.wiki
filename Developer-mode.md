## 🧑‍💻 Developer mode

Developer mode adds extra information to Settings and lets the app write a **log file**, which helps us find out what went wrong when you [report an issue](How-to-report-issues).

### Turn it on

1. Open **Settings → App → Developer**.
2. Turn on **Enable developer mode**. Settings now shows extra details about the app and its connection.
3. Only when we ask for a log: turn on **Enable log to file**.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/nodinosaur/ha_tv_dashboard_wiki/images/tv/settings-app-developer.jpg" alt="Settings → App → Developer" width="760">
</p>

> [!WARNING]
> **Turn the log off when you're done.** The file grows large, and a damaged file can crash the app. Turning **Enable log to file** off and restarting the app deletes the file. If it doesn't, delete it yourself from `Documents/HATVDash/` on the TV.

### Where's the log?

`/sdcard/Documents/HATVDash/app_logs.txt` on the TV. [How to get logs](How-to-get-logs) shows how to copy it to your computer.
