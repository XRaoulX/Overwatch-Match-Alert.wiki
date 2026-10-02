# 🔧 Configuration & Troubleshooting Guide

This guide covers all persistent settings in `config.ini`, log file management, and solutions to common troubleshooting questions.

---

## 1. App Data Directory Structure

All user configurations, logs, and debug artifacts are stored in:
`C:\Users\<YourUsername>\.ow_notifier\`

You can open this folder at any time by right-clicking the tray icon and selecting **"Open App Data Folder..."**.

### Contents of `.ow_notifier`:
- **`config.ini`**: Main configuration file.
- **`ow_notifier.log`**: Application logs (automatically rotates, capped at 5MB).
- **`ntfy_android_backup.json`**: Generated mobile backup file.
- **`debug_screenshots/`**: Generated when Debug Mode is enabled; holds recent captured frames.

---

## 2. Configuration (`config.ini`) Reference

```ini
[Settings]
# Automatically brings Overwatch 2 to the front when a match is found (true/false)
auto_focus = true

# Pauses background media (Spotify, YouTube, VLC) before focusing the game (true/false)
pause_media = true

# Saves the last 10 capture frames to debug_screenshots/ and enables verbose logging (true/false)
debug_mode = false

[PhoneAlerts]
# Enables or disables mobile push notifications via ntfy.sh (true/false)
enabled = true

# Your unique, private ntfy.sh channel topic (keep this secret)
ntfy_topic = ow_alert_a1b2c3d4

[CustomTemplates]
# Set to true to load extra templates from your custom_templates folder (true/false)
enabled = false

# Directory path (relative to the .exe or an absolute path)
directory = custom_templates
```

---

## 3. Troubleshooting & FAQ

### ❓ "The tray icon stays gray or won't detect the game"
1. **Ensure Overwatch 2 is running:** The game must be running and the main menu or queue must be open.
2. **Check Display Mode:** The game **MUST** be in **Borderless Windowed** or **Windowed** mode. Fullscreen exclusive or minimizing to the taskbar will freeze Windows DWM frame updates.
3. **Target Window Selection:** In the tray menu, check **Select Target Window** and ensure it's locked onto the active `Overwatch` window.

---

### ❓ "Phone alerts aren't arriving or are delayed"
1. **Test Connectivity:** Right-click the PC tray icon and click **Test Phone Alert**.
2. **Instant Delivery:** In the phone `ntfy` app, tap on the **Overwatch Match Alert** subscription, tap the gear icon, and ensure **Instant delivery** is toggled **ON**.
3. **Battery Optimization:** On Android devices, go to your phone's **Settings → Apps → ntfy → Battery** and set it to **Unrestricted** (or "Don't optimize"). This prevents Android's Doze mode from putting the background connection to sleep.

---

### ❓ "A match popped but the app didn't alert me"
1. Right-click the tray icon and enable **🐛 DEBUG MODE ON**.
2. During your next queue, let the match pop.
3. Click **Open App Data Folder...** and open `ow_notifier.log`. Search for `Best match` to see the confidence score of templates.
4. Check the `debug_screenshots/` folder to see the exact frames captured by the scanner.
5. If Blizzard updated a banner or changed an icon, you can take one of the images from `debug_screenshots/`, mask the background black in any image editor, and drop it into `custom_templates/`!
