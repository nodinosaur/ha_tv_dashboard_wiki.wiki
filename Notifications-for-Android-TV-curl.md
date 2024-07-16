
```bash
# When tesitng on Emulator:
adb forward tcp:7676 tcp:7676 

curl http://localhost:7676/
# output: OK 2024-07-14 05:26:48

curl http://localhost:7676/available
# output: OK 2024-07-14 05:26:48

curl http://localhost:7676/about
# output: 110
# the app version number

curl http://localhost:7676/show
# output: No params given - 2024-07-14 05:26:48
```

### Test from a browser the using host address of the Android TV device:

```bash
# is alive?
curl http://<host-ip-address>:7676/
# output: OK 2024-07-14 05:26:48

# is available
curl http://<host-ip-address>:7676/available
# output: OK 2024-07-14 05:26:48

# app verion?
curl http://<host-ip-address>:7676/about
# output: 110
# the app version number

# not implemented?
curl http://<host-ip-address>:7676/show
# output: No params given - 2024-07-14 05:26:48
```

### Send a test notification from command line

Create a folder and navigate to it.
Ensure the folder contains the following:
- a test image called `image_night.jpg`
- a test icon called `nest_doorbell_150px.png`, which is 150px x 150px
- a text file called `message.txt` with the following:
   - file `message.txt` contents

  ```json
  '{"message":"Doorbell pressed","filter":"doorbell","entity_id":"camera.front_door","camera_name":"Front Door","video":"hls"}'
  ```
Send the notification from your computer command line, edit the link to your devices IP keeping the port as 7676.

```bash
# A notification

curl -X POST http://localhost:7676/ \
  -F "filename=@nest_doorbell_150px.png;filename=image;type=application/octet-stream" \
  -F "filename2=@image_night.jpg;filename=image;type=application/octet-stream" \
  -F "msg=@msg.txt;filename=msg;type=text/plain" \
  -F "title=TITLE;filename=title" \
  -F "duration=5;filename=duration" \
  -F "bkgcolor=teal;filename=bkgcolor" \
  -F "fontsize=0;filename=fontsize" \
  -F "position=0;filename=position" \
  -F "transparency=5;filename=transparency" \
  -F "interrupt=1;filename=interrupt"
  ```

