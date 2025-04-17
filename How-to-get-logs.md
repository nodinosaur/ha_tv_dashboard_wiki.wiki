
### How to get Logs:



**1.** If you open the app, go to `Settings` => `App Config` => `Developer Mode` and `enable` and  then `Enable Log to file`. See [Developer mode](Developer-mode) for visual directions.

**2.** **_Read the notice!_** Logs will get big if you don't switch them off.
  -  On some systems you will need to force stop and restart the app for the app logs to start working, confirm with point 4 below.

**3.** If you know how to use ADB to connect to the device from your computer, then grab system logs by opening a terminal on your computer, connect to the device and download logs by typing:

_replace the IP address below with your devices IP, the second line will confirm if you're connected:_ 
```
adb connect 192.168.10.50
adb devices
```

the following line will save adb logs to a file on your computer in the current terminal window directory
```
adb logcat > deviceLogs.txt
```

You can then start your logging session.

Once you have gone through the steps to replicate the issue, then click back into the Terminal window and stop the logging by pressing `control + c`

**4.** Then using adb find the apps developer logs and get the current directory.
```
adb shell
cd /sdcard/Documents/HATVDash
ls
pwd
```
hopefully you will see `app_logs.txt`then pull that to your computer, on your computer open another terminal window and type:

```
adb pull /sdcard/Documents/HATVDash/apps_log.txt .
```

**5.** Disable logging in `Enable Log to file`.


When you get a chance, could you take a picture of this page so we can see some details about the device (possibly you can confirm if it is accurate)?
`Settings` => `About` => `Device`