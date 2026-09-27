# FAQ

This page collects common questions and solutions for using Ava.

---

## Connection Issues

### Device not discovered by Home Assistant

**Possible causes:**
1. Device and HA not on same network
2. Firewall blocking connection
3. Ava service not started

**Solutions:**
1. Ensure device and HA connected to same WiFi
2. Check router firewall settings, open port 6053
3. Start voice satellite service in Ava
4. Try manually adding device (enter IP address)
5. On Android 14+, make sure Ava has started its foreground service and is not killed by battery optimization

### Connection frequently disconnects

**Possible causes:**
1. Unstable network
2. Ava killed by system
3. Battery optimization restrictions
4. Android 14+ foreground-service rules delaying startup or restart
5. CPU entering deep sleep when screen turns off (battery tablets)

**Solutions:**
1. Check WiFi signal strength
2. Disable battery optimization for Ava
3. Add Ava to system whitelist
4. Keep device charging
5. Restart the voice satellite from the Ava sidebar or Home Assistant button if it did not auto-recover
6. Since 0.5.9, startup and recovery are more resilient on Android 14+ — ensure you are on the latest version
7. **0.7.3:** Enable **Keep CPU awake when screen is off** in **Settings → Service features → Keep Running** — prevents deep sleep from swallowing the HA heartbeat on battery tablets

### How to disable battery optimization

1. Open phone **Settings**
2. Go to **Battery** or **App Management**
3. Find **Ava**
4. Select **Unrestricted** or **Allow background activity**

### Keep Running (0.7.3)

The old **Auto Restart** page was renamed and expanded into **Keep Running** in 0.7.3. It consolidates three independent mechanisms that keep Ava alive:

| Setting | What it does | Default |
|---------|-------------|---------|
| **Auto Restart** | After device reboot or app update, launch Ava and start the voice service automatically | On |
| **Crash recovery** | If the app process dies unexpectedly (native crash, GPU crash, OOM kill), Ava relaunches itself — Android 10+ needs Display over other apps permission | On |
| **Keep CPU awake when screen is off** | Holds a partial wake lock so the CPU does not enter deep sleep while the screen is off — keeps the HA WebSocket heartbeat and Wi-Fi alive on battery tablets | On |

Path: **Settings → Service features → Keep Running**

**How crash recovery works:** A sticky background service and a heartbeat alarm are both registered with the OS in advance. If the process dies below anything Java can catch (native signal, WebView GPU crash), Android restarts the sticky service and the alarm recreates the process. A 2-minute throttle prevents startup crash loops. Ava only self-heals if it was in the foreground when it died — background deaths are left to the system.

**How auto-restart works:** Without root, Ava relies on the system boot broadcast. With Shizuku, it can bypass OEM battery restrictions. With root (Magisk), it also writes a boot script that starts Ava immediately after reboot — before the system even finishes booting.

> **Tip:** If Ava disappears after a device reboot on a white-label tablet, the OEM likely killed the boot broadcast. Enable Ava Accessibility as a fallback, or use Shizuku/root for the boot script path.

The system prompt to ignore battery optimization appears **at most once** per device (0.7.4). A service restart will not ask again. You can still grant it from onboarding, the permission page, or service settings.

If a settings file is damaged, Ava keeps a backup before restoring factory defaults. Home Assistant login and wake words are not wiped with no copy left (0.7.4).

---

## Voice Issues

### Ava cannot hear me

**Checklist:**
- [ ] Microphone permission granted
- [ ] Mute mode disabled
- [ ] Voice Channel enabled
- [ ] Device volume not muted
- [ ] Wake word configured correctly

**Solutions:**
1. Check microphone permission in phone settings
2. Disable mute in Ava settings
3. Press volume keys to increase volume
4. Try different wake word
5. Try different System Recording Mode

### Wake word recognition inaccurate

**Possible causes:**
1. Environment too noisy
2. Pronunciation unclear
3. Too far from device
4. Sensitivity too low

**Solutions:**
1. Use in quiet environment
2. Speak wake word clearly and slowly
3. Move closer to device
4. Increase wake word sensitivity
5. Enable noise suppression
6. Try other wake words
7. Try OpenWakeWord — its shared embedding + consecutive-hit gate is more robust to noise. microWakeWord remains the lightweight always-on default.

### Wake word doesn't work during music playback

1. Enable **Software echo cancellation** in Settings -> Voice Config
2. This cancels Ava's own playback from the microphone input

### Hallway or TV keeps waking the tablet

1. Try **Strict+** on the wake slider (past the old end) — [Wake Word Engines](Voice-Control/Wake-Word-Engines#strict-and-max-074)
2. Turn on **Wake learning** and use the tablet normally for a few days
3. Or switch **Wake mode** to **Button** at night — [Wake mode](Voice-Control#wake-mode-075)

### STT ends while I am still talking

Finished speaking detection (0.7.7) may be on **Aggressive** (0.25 s). Set **Relaxed** (1.25 s) under Voice Config → STT. The same item exists on this satellite in Home Assistant.

### Voice dies on Android 5 or 6 as soon as text comes back

Update to 0.7.7. Those old systems can finish the voice path; an earlier build stopped the moment recognized text arrived.

### Settings chrome will not stay open

It folds about 10 seconds after the last touch (0.7.5). Touch the screen again to bring it back. Landscape can use split view (list and detail) from **Advanced → Settings style**. The main list can show a bottom pull-handle on the same page (0.7.3).

Device Controls puts restart/exit and crash records side by side (0.7.5).

### Two tablets stole the same Home Assistant device

They shared one ESPHome identity ([#221](https://github.com/knoop7/Ava-Pro/issues/221)). On each unit open **Device identity** and regenerate. New installs mix in the wlan0 MAC. Or [clone](Backup#clone-075) so the receiver never copies the node name.

### Speech recognition results incorrect

This is usually a Home Assistant issue:
1. Check HA voice assistant configuration
2. Ensure Whisper and other components working
3. Check network latency
4. Try speaking more clearly

### No voice response

**Checklist:**
- [ ] HA TTS configured correctly
- [ ] Ava volume not muted
- [ ] Network connection normal

---

## Voice Messages & Calls Issues

### Cannot find nearby Ava devices

1. Ensure all devices are on the same LAN
2. Check firewall settings
3. Ensure Voice Messages is enabled on receiving devices
4. Try restarting the service on both devices

### Voice message not received

1. Check if **Receive Voice Messages** is enabled on the target device
2. Check network connection
3. Check if the microphone is busy (voice assistant active)

### Voice call doesn't connect

1. Ensure both devices are on the same LAN
2. Check if the target device has **Answer Incoming Calls** enabled
3. The target device may not have answered within 1 minute

See [Voice Messages & Calls](Voice-Messages-Calls) for details.

---

## Display Issues

### Screensaver not showing

**Checklist:**
- [ ] Screensaver enabled
- [ ] Overlay permission granted
- [ ] Timeout configured
- [ ] Screensaver URL correct (if using web screensaver)

**Solutions:**
1. Enable screensaver in settings
2. Grant overlay permission
3. Set appropriate timeout
4. Try built-in Xiaomi Wallpaper

### Floating windows not showing

**Checklist:**
- [ ] Overlay permission granted
- [ ] Specific floating window enabled (Dream Clock, Simple Clock, etc.)
- [ ] No other overlay blocking

**Solutions:**
1. Check overlay permission
2. Enable specific floating window in Settings -> Extensions
3. Try restarting service

See [Floating Windows](Floating-Windows) for details.

### Notification scenes not showing

**Checklist:**
- [ ] Overlay permission granted
- [ ] Scene ID correct
- [ ] HA service call successful

**Solutions:**
1. Check overlay permission
2. Confirm scene ID spelling
3. Test service call in HA Developer Tools

### Browser showing blank

**Possible causes:**
1. URL incorrect
2. Network issue
3. Rendering issue
4. WebView outdated

**Solutions:**
1. Check if URL is accessible
2. Check network connection
3. Try switching render mode (hardware/software)
4. Try switching to GeckoView engine
5. Update system WebView

See [Browser](Browser) for details.

### Browser keyboard doesn't work

1. This may be a WebView issue on certain devices
2. Try switching to GeckoView engine
3. Check if the system WebView is up to date

---

## Permission Issues

### What permissions are required

| Permission | Purpose | Required |
|------------|---------|----------|
| Microphone | Voice input | Yes |
| Overlay | Display screensaver, notifications, floating windows | Yes |
| Foreground Service | Keep service running | Yes |
| Camera | Photos and video | No |
| Bluetooth | Presence detection and BLE proxy | No |
| Location | Bluetooth scanning | No |

### How to grant overlay permission

1. Open phone **Settings**
2. Go to **Apps** -> **Ava**
3. Find **Permissions** or **Special permissions**
4. Enable **Display over other apps** or **Overlay**

### The overlay switch is greyed out / missing (Echo Show, LineageOS, Android Go)

Android 10+ disables the "Display over other apps" switch on any build with `ro.config.low_ram=true`. The LineageOS 18.1 ports for Echo Show 5/8 (`checkers`, `cronos`, `crown`) ship that flag, and Fire OS hides the page entirely. The page may open, but the toggle cannot be turned on.

Ava handles this in onboarding: it grants the permission itself through root or Shizuku, and otherwise shows the ADB command and waits for you to run it. `pm grant` does **not** work for this permission — only `appops` does. Run it from a normal or root `adb shell` (confirmed on Echo Show 8 / crown):

```bash
adb shell cmd appops set com.example.ava SYSTEM_ALERT_WINDOW allow
```

Ava detects the grant within a couple of seconds; no restart is needed.

### Shizuku not working

1. Ensure Shizuku is installed and running
2. Enable via wireless debugging or ADB
3. Go to Settings -> Permissions -> Shizuku Authorization
4. Tap Authorize

See [Permissions](Permissions) for detailed guide.

---

## Performance Issues

### Device overheating

**Possible causes:**
1. Screen on for extended periods
2. Video stream frame rate too high
3. Too many background tasks

**Solutions:**
1. Lower screen brightness
2. Use screensaver (moves content)
3. Lower video frame rate and resolution
4. Disable unused features

### Battery draining fast

**Solutions:**
1. Keep device charging
2. Enable "Turn off in dark"
3. Lower screen brightness
4. Reduce background refresh frequency
5. Use Balanced or Low Power Bluetooth scan

### App lagging

**Solutions:**
1. Restart Ava service
2. Clear app cache
3. Reduce simultaneous features
4. Check device storage space
5. Enable Sendspin Optimization Mode for low-memory devices

---

## Update Issues

### How to update Ava

**Auto update:**
Ava checks for updates periodically and auto-downloads new versions.

**Manual update:**
1. Visit GitHub Releases
2. Download latest APK
3. Install over old version

### Settings lost after update

Settings stored in app data, normal updates won't lose them. If lost:
1. Check if uninstalled then reinstalled (clears data)
2. Reconfigure settings

---

## Android System Compatibility

### MIUI/Xiaomi

**Common issues:**
- Background service killed
- Overlay permission restricted
- Auto-start disabled

**Solutions:**
1. Settings -> Apps -> Ava -> Battery saver -> No restrictions
2. Settings -> Apps -> Ava -> Permissions -> Background pop-up -> Allow
3. Settings -> Apps -> Auto-start management -> Allow Ava
4. Add Ava to battery optimization whitelist

### Huawei/Honor EMUI/HarmonyOS

**Common issues:**
- App killed by battery management
- Overlay permission needs extra setup

**Solutions:**
1. Settings -> Apps -> App launch management -> Ava -> Allow manual management
2. Settings -> Battery -> App launch management -> Ava -> Allow all
3. Settings -> Apps -> Ava -> Permissions -> Overlay -> Allow

### OPPO/Realme ColorOS

**Common issues:**
- Background running restricted
- Notification permission needs separate enabling

**Solutions:**
1. Settings -> Battery -> More battery settings -> Optimization strategy -> Ava -> Don't optimize
2. Settings -> Apps -> Ava -> Permissions -> Allow background running
3. Settings -> Notifications -> Ava -> Allow notifications

### vivo/iQOO OriginOS

**Common issues:**
- Background service restricted
- Auto-start needs manual enabling

**Solutions:**
1. Settings -> Battery -> Background power consumption -> Ava -> Allow high power consumption
2. Settings -> Apps & permissions -> Auto-start management -> Ava -> Allow

### Samsung One UI

**Common issues:**
- Battery optimization kills background service

**Solutions:**
1. Settings -> Apps -> Ava -> Battery -> Unrestricted
2. Settings -> Battery and device care -> Battery -> Background usage limits -> Add Ava to Never auto disable

### Stock Android/Pixel

Usually fewer issues, but still need:
1. Settings -> Apps -> Ava -> Battery -> Unrestricted

### Other Brands/Generic Systems

Most issues are permission-related, general solutions:

**Background running permission:**
1. Settings -> App management -> Ava -> Battery/Power saving -> Unrestricted/Don't optimize
2. Settings -> Battery -> Background management -> Allow Ava background running

**Overlay permission:**
1. Settings -> App management -> Ava -> Permissions -> Overlay/Display over other apps
2. Some systems may have it under "Special permissions"

**Auto-start permission:**
1. Settings -> App management -> Auto-start management -> Allow Ava
2. Some systems may have it in "Security Center" or "Phone Manager"

**General tips:**
- Add Ava to battery optimization whitelist
- Lock Ava in recent tasks (tap lock icon on card)
- Keep device charging

---

## Technical Issues

### WebView crash

**Possible causes:**
1. WebView version outdated
2. Insufficient memory
3. Web content too complex

**Solutions:**
1. Update system WebView (via Play Store)
2. Switch to software rendering mode
3. Try GeckoView engine
4. Ava has built-in crash recovery, will auto-rebuild WebView

### GeckoView engine install failed

1. Check device architecture (arm64-v8a or armeabi-v7a required)
2. Check network connection
3. Ensure overlay permission is granted
4. Try again later if download fails

See [Browser](Browser) for GeckoView details.

### Scenes not loading

**Possible causes:**
1. Network cannot access GitHub
2. Cache corrupted

**Solutions:**
1. Check network connection
2. Restart Ava app
3. Scenes cache locally, next startup loads from cache first

### Bluetooth proxy not working

**Checklist:**
- [ ] Bluetooth permission granted
- [ ] Location permission granted (Android requirement)
- [ ] Bluetooth enabled
- [ ] Check capability tier in Settings -> Bluetooth

See [Bluetooth](Bluetooth) for details.

### Sendspin / Music Assistant sync issues

1. Check Sendspin Sync Offset in Settings -> Extensions -> Media Player
2. Try enabling Sendspin Optimization Mode for low-memory devices
3. Check network connection between devices
4. Ensure all devices use the same audio format

See [Sendspin](Sendspin) for details.

### Quick Entity panel not controlling entities

1. Check if entity IDs are correct
2. Check if entities exist in Home Assistant
3. Check supported entity types: switch, button, light, sensor, binary_sensor, cover, climate, fan, input_boolean, input_number, input_select, input_text, scene, script, vacuum, water_heater, timer, camera

See [Quick Entity](Quick-Entity) for details.

### Mod Store not loading

1. Check network connection
2. Tap Refresh in Mod Store
3. Check if mods are available for your device

See [Mod Store](Mod-Store) for details.

---

## How to report issues

1. Visit GitHub Issues: https://github.com/knoop7/Ava-Pro/issues
2. Use the appropriate issue template (Bug Report, Feature Request, or Contribution)
3. Provide device info, Android version, and Ava version
4. Attach logs and screenshots if possible

---

## Other Issues

### How to restart service

1. Go to **Settings** -> **Voice Config**
2. Tap **Stop Service**
3. Wait a few seconds
4. Tap **Start Service**

### How to view logs

Use ADB to view logs:
```bash
adb logcat | grep -i ava
```

Or use the in-app debug log:
1. Go to **Settings** -> **Debug**
2. Tap **Copy logs**

---

*Back to [Home](Home)*
