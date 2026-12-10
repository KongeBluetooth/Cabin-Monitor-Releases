# Cabin Monitor releases

Downloads for the Cabin Monitor, a small logger that records temperature,
humidity, pressure and light at a remote cabin and uploads them over Wi-Fi.

Go to **[Releases](../../releases)**:

| File | What it is |
|------|------------|
| `monitor-viewer-<version>.apk` | Monitor Viewer app for Android (12 or newer): view-only access to a monitor someone shared with you |
| `cabin-firmware-<version>.bin` | Logger firmware, installed by the Remote Environment Monitor app over Bluetooth |

The full Remote Environment Monitor app, which sets up and updates a
monitor, is handed out by the monitor's owner and is not published here.

## Viewing a shared monitor

Open the share link the owner sent you. The page it opens offers the
Monitor Viewer download and a button that adds the monitor to the app.
The app is not on the Play Store: open the `.apk` and allow your browser
to install apps when Android asks. Updates install over the old version.

## Updating the logger

In the Remote Environment Monitor app, connect to the logger and open
**Firmware**. The app finds the newest firmware here and installs it over
Bluetooth. The logger restarts by itself.

Released firmware contains no Wi-Fi passwords or ThingSpeak keys. Those are
set from the app and stay on the logger.
