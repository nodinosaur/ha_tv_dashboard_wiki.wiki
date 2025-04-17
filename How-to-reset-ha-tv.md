### How to reset HA TV Dashboard and remove from Home Assistant

**To make the app usable again you'll need to reset the app, so:**

Follow these steps to reset the HA TV Dashboard app:
- `Device's Settings`, 
- find `Apps`, 
- then `All Apps` 
- find `HA TV Dashboard` 
- and then `Force Stop`, 
- `Clear Cache` and `Clear Data`.

### Remove references from Home Assistant:

1. You can delete any devices registrations from Home Assistant on the URL below.
`http://<home-assistant-ip>:8123/config/integrations/integration/mobile_app`
2. Click the overflow menu next to the device you want to remove and then choose delete from the list
3. You can then start the _HA TV Dashboard_ app again and use the name you had previously chosen.


If the issue consists after a retry enable logs and grab those. Raise an issue explaining clearly step-by-step what you are doing and we'll do our best to help.

**[How to get Logs](How-to-get-logs)**

