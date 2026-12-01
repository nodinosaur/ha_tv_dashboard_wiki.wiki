## 🔄 Reset HA TV Dashboard

If the app is stuck and nothing else helps, clear its data and start again. You'll sign in again and redo your settings.

### 1️⃣ Clear the app's data on the TV

In the TV's own settings:

**Settings → Apps → All apps → HA TV Dashboard**, then:

1. **Force stop**
2. **Clear cache**
3. **Clear data**

The menu names vary a little between TVs.

### 2️⃣ Remove the old TV from Home Assistant

Otherwise Home Assistant keeps the old registration, and the new one may get a name ending in `_2`, which changes its notify action.

1. In Home Assistant, open **Settings → Devices & services → Mobile App**.
2. Open the TV's device, select ⋮ → **Delete**.

### 3️⃣ Sign in again

Open the app and [sign in](HA-TV-Dashboard-configure-app). Use the same TV name as before, and your automations' `notify.mobile_app_<tv>` keeps working.

> [!TIP]
> Still not right? [Get the logs](How-to-get-logs) and [tell us](How-to-report-issues) step by step what you did.
