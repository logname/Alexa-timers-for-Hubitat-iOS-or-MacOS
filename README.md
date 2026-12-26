# Echo Speaks Alexa Timers for Hubitat and Apple Shortcuts

See your Alexa timers in Hubitat, and copy them to your iOS or MacOS device with an Apple Shortcut.

This is an **unofficial modification** of [Echo Speaks](https://github.com/tonesto7/echo-speaks) by Anthony Santilli. It is not supported or endorsed by the original authors, Amazon, Hubitat or Apple.

## What it does

- Adds timer attributes to Echo Speaks devices in Hubitat
- Shows timers on dashboards and makes them available to Rule Machine and Maker API
- Copies running Alexa timers to iOS or MacOS timers, skipping ones already copied

## Requirements

- A Hubitat hub with Echo Speaks already installed and working, including its server
- Maker API (for the Shortcut)
- iOS 17 or later for multiple iOS or MacOS timers

## Files

| File | Purpose |
|---|---|
| `echo-speaks.groovy` | Modified Echo Speaks app |
| `echo-speaks-device.groovy` | Modified Echo Speaks Device driver |
| `Alexa-Timers.shortcut` | Apple Shortcut |

## Install on Hubitat

1. Back up your hub.
2. In **Apps Code**, replace the Echo Speaks app code with `echo-speaks.groovy` and save.
3. In **Drivers Code**, replace Echo Speaks Device with `echo-speaks-device.groovy` and save.
4. Open the Echo Speaks app and click **Done**. This starts the timer polling.
5. Set an Alexa timer, open that Echo's device page and click **Refresh Timers**.

> **Warning:** updating Echo Speaks through Hubitat Package Manager, or using **Import** in the code editor, will overwrite these changes.

## Device attributes

| Attribute | Description |
|---|---|
| `timerCount` | Number of running and paused timers |
| `timerStatus` | `running`, `paused` or `none` |
| `nextTimerName` | Name of the next timer |
| `nextTimerEnds` | Time it ends |
| `nextTimerRemaining` | Time left, such as `4:32` |
| `nextTimerMinutes` | Time left as minutes.seconds, such as `4.32` (not a decimal fraction of a minute) |
| `nextTimerSeconds` | Seconds left, 0 if nothing is running |
| `timerTile` | Text for a dashboard Attribute tile (up to 5 timers) |
| `timersJson` | Up to 8 timers as JSON |

Each `timersJson` entry has `key`, `name`, `status`, `minutesLeft`, `timeLeft`, `minutesDotSeconds`, `seconds` and `ends`.

The **Refresh Timers** command checks Alexa now. The **Timer countdown update interval** setting on the device page defaults to 5 seconds.

## Apple Shortcut

### Set up Maker API

1. Add the built-in **Maker API** app, select your Echo device and click **Done**.
2. Open the **Maker API** app again, and scroll down to the section **Local Endpoints**.
3. Under the heading **Device Endpoints**, find the subheading **Get device info**.
4. Copy the URL up to, and including [Device ID]

**Example:** http://HUB_IP/apps/api/APP_ID/devices/[DEVICE_ID]


### Add the Shortcut

1. Open `Alexa-Timers.shortcut` on your Mac or iPhone and add it.
2. When asked for the address, replace the example MakerAPI address in the Shortcut  `http://HUB_IP/apps/api/APP_ID/devices/DEVICE_ID` with the URL you copied from the Maker API app.
3. Open the **Maker API** app again, and scroll down to the section **Local Endpoints** again
4. Copy the access token at the end of any one of the **Device Endpoints** after `access_token=`
5. Where the Shortcut app is asking the Maker API access token, replace the word `TOKEN` with the alphanumeric token (including dashes) that you copied in the previous step.
6. Press the **Add Shortcut** button.
> **iOS 27:** If **Add Shortcut** does nothing after you enter the token, tap **Skip Setup**. The shortcut is added with the values you typed. Select **Edit** on the newly added Shortcut and check that the address and token appear in the first two Text actions.
7. On first run of the Shortcut, select **Allow** when asked to allow network, file and notification access. 

To use it away from home, enter the Maker API cloud address instead, up to and including the device ID.

### Use it

Set a timer on your Echo, wait a few seconds, then run the shortcut. It copies each running timer once.

> **Note:** On first run, the Shortcut may ask to use 1 text item in a file, and it may also ask to allow the Shortcut to append (null) to a text file. Select **Always Allow** for both questions. 

Copied timers are recorded in `alexa-timers.txt` in the Shortcuts folder of iCloud Drive. Delete that file to reset the list.

> **Warning:** If you delete a timer on iOS or MacOS, but timers are still running on the Alexa device, the same Alexa timers will not be recreated on your iOS or MacOS device by running the Shortcut again. This is becuse the timer's unique key has already been recorded in `alexa-timers.txt` in the Shortcuts folder of iCloud Drive. This prevents duplicates of existing running Alexa timers when the Shortcut app is run again to add additional timers to iOS or MacOS after they have been created on the Alexa device.

## Limitations

- Echo Speaks has no live push for this, so the app checks Amazon once a minute.
- Amazon's notification API is unofficial and could change.
- Zone devices do not support timers.
- Pausing or cancelling on Alexa does not change timers already copied to the iPhone.
- One shortcut setup reads the timers from one Echo.

## Troubleshooting

- **No timer running:** check `timersJson` on the device page and try **Refresh Timers**.
- **400 errors:** look for spaces or line breaks in the address you entered.
- **Token errors:** check the access token.

## Security

Never publish your access token. It controls the devices selected in Maker API, including sending voice commands to your Echo. If it has been exposed, create a new one.

## Attribution and license

Based on **Echo Speaks**, Copyright 2018-2025 Anthony Santilli, with code contributions by @nh.schottfam.
Original project: https://github.com/tonesto7/echo-speaks

Echo Speaks is licensed under the [Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0). The modified files here are distributed under the same license; see `LICENSE`. The software is provided "as is", without warranties or conditions of any kind.

### Changes from the original (December 2026)

- **App:** fetches uncached notifications, includes paused timers and their names and durations, sends timers to each Echo device, and polls every minute.
- **Driver:** adds the timer attributes, the Refresh Timers command, the countdown and the update interval setting.
