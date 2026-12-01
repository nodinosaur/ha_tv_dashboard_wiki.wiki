## 🪵 How to get logs

When something goes wrong, logs show us what the app was doing. There are two kinds, and the more you can send, the quicker we can help.

| Log | What it is | You need |
| :--- | :--- | :--- |
| 📄 **App log** | The app's own log file | The TV only (and ADB to copy it off) |
| 🤖 **System log** (`logcat`) | Everything Android logged, including crashes | A computer with [ADB](https://developer.android.com/tools/adb) |

### 1️⃣ Turn on the app log

On the TV, **Settings → App → Developer**: turn on **Enable developer mode**, then **Enable log to file**. See [Developer mode](Developer-mode).

> [!NOTE]
> On some TVs the log only starts after the app restarts. Force stop it (**TV Settings → Apps → HA TV Dashboard → Force stop**) and open it again.

### 2️⃣ Connect your computer to the TV

Turn on **USB debugging** or **Network debugging** in the TV's **Developer options**, then on your computer (replace the address with your TV's):

```bash
adb connect 192.168.1.50
adb devices
```

The second command should list your TV. The first time, the TV asks you to allow the computer.

### 3️⃣ Record the system log while it goes wrong

Start recording, then do whatever makes the problem happen on the TV:

```bash
adb logcat > tv-logs.txt
```

When you're done, press <kbd>Ctrl</kbd>+<kbd>C</kbd> to stop. `tv-logs.txt` is in the folder your terminal is in.

### 4️⃣ Copy the app log

```bash
adb pull /sdcard/Documents/HATVDash/app_logs.txt .
```

### 5️⃣ Turn the app log off

**Settings → App → Developer → Enable log to file**: off. Then restart the app to delete the file.

### 6️⃣ Send them

[Email us](How-to-report-issues) both files, what you did, and what you expected. A photo of **Settings → About → Device** helps too: it shows the TV, Android version and app version.

> [!CAUTION]
> Logs can contain your Home Assistant address and entity names. Tokens and passwords are masked, but have a look before you post a log anywhere public.
