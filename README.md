# Cabin Monitor releases

Downloads for the Cabin Monitor, a small logger that records temperature,
humidity, pressure and light at a remote cabin and uploads them over Wi-Fi.

Go to **[Releases](../../releases)** and download from the newest one:

| File | What it is |
|------|------------|
| `RemoteEnvironmentMonitor-<version>.apk` | Remote Environment Monitor app for Android (12 or newer) |
| `cabin-firmware-<version>.bin` | Logger firmware, installed from the app over Bluetooth |

## Installing the app

The app is not on the Play Store. On the phone, open the `.apk` from the
release page and allow your browser to install apps when Android asks.
Updates install over the old version and keep your settings.

## Updating the logger

1. Download the firmware `.bin` to the phone.
2. In the Remote Environment Monitor app, connect to the logger and open **Firmware**.
3. Choose the file and press **Flash**. Keep the phone near the logger
   until it says the update is done. The logger restarts by itself.

Released firmware contains no Wi-Fi passwords or keys. Those are set once
from the app and stay on the logger.
