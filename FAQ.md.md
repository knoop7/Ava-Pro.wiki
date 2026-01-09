# Frequently Asked Questions

This page collects common questions and solutions for using Ava.

---

## Connection Issues

### Device not discovered by Home Assistant?

**Possible Causes:**
1. Device and HA not on same network
2. Firewall blocking connection
3. Ava service not started

**Solutions:**
1. Ensure device and HA connected to same WiFi
2. Check router firewall settings, open port 6053
3. Start Voice Satellite service in Ava
4. Try manually adding device (enter IP address)

### Connection frequently drops?

**Possible Causes:**
1. Unstable network
2. Ava killed by system
3. Battery optimization restrictions

**Solutions:**
1. Check WiFi signal strength
2. Disable battery optimization for Ava
3. Add Ava to system whitelist
4. Keep device charging

### How to disable battery optimization?

1. Open phone **Settings**
2. Go to **Battery** or **App Management**
3. Find **Ava**
4. Select **Unrestricted** or **Allow background activity**

---

## Voice Issues

### Ava can't hear me?

**Checklist:**
- [ ] Microphone permission granted
- [ ] Mute mode disabled
- [ ] Device volume not muted
- [ ] Wake word set correctly

**Solutions:**
1. Check microphone permission in phone settings
2. Disable mute in Ava settings
3. Press volume buttons to increase volume
4. Try different wake word

### Wake word recognition inaccurate?

**Possible Causes:**
1. Environment too noisy
2. Pronunciation not standard
3. Too far from device

**Solutions:**
1. Use in quiet environment
2. Speak wake word clearly and slowly
3. Move closer to device
4. Try other wake words

### Speech recognition results wrong?

This is usually a Home Assistant issue:
1. Check HA voice assistant configuration
2. Ensure Whisper etc. components working
3. Check network latency
4. Try speaking more clearly

### No voice response?

**Checklist:**
- [ ] HA TTS configured correctly
- [ ] Ava volume not muted
- [ ] Network connection normal

---

## Display Issues

### Screensaver not showing?

**Checklist:**
- [ ] Screensaver switch enabled
- [ ] Overlay permission granted
- [ ] Timeout set
- [ ] Screensaver URL correct (if using web screensaver)

**Solutions:**
1. Enable screensaver in settings
2. Grant overlay permission
3. Set appropriate timeout
4. Try built-in Xiaomi Wallpaper

### Weather not showing?

**Checklist:**
- [ ] Weather switch enabled
- [ ] City selected
- [ ] Selected city is in China
- [ ] Network connection normal

**Note:** Weather feature only supports cities in China!

### Notification scene not showing?

**Checklist:**
- [ ] Overlay permission granted
- [ ] Scene ID correct
- [ ] HA service call successful

**Solutions:**
1. Check overlay permission
2. Confirm scene ID spelling correct
3. Test service call in HA Developer Tools

### Browser shows blank?

**Possible Causes:**
1. URL incorrect
2. Network issue
3. Rendering issue

**Solutions:**
1. Check if URL is accessible
2. Check network connection
3. Try switching render mode (hardware/software)

---

## Permission Issues

### What permissions are needed?

| Permission | Purpose | Required |
|------------|---------|----------|
| Microphone | Voice input | ✅ |
| Overlay | Display screensaver, notifications, etc. | ✅ |
| Foreground Service | Keep service running | ✅ |
| Camera | Photos and video | ❌ |
| Bluetooth | Presence detection | ❌ |
| Location | Bluetooth scanning | ❌ |

### How to grant overlay permission?

1. Open phone **Settings**
2. Go to **Apps** → **Ava**
3. Find **Permissions** or **Special permissions**
4. Enable **Display over other apps** or **Overlay**

### How to re-grant permission after denial?

1. Open phone **Settings**
2. Go to **Apps** → **Ava** → **Permissions**
3. Manually enable needed permissions

---

## Performance Issues

### Device overheating?

**Possible Causes:**
1. Screen on for long time
2. Video stream frame rate too high
3. Too many background tasks

**Solutions:**
1. Lower screen brightness
2. Use screensaver (moves content)
3. Lower video frame rate and resolution
4. Disable unused features

### Battery draining fast?

**Solutions:**
1. Keep device charging
2. Enable light sensor screen off
3. Lower screen brightness
4. Reduce background refresh frequency

### App lagging?

**Solutions:**
1. Restart Ava service
2. Clear app cache
3. Reduce simultaneously enabled features
4. Check device storage space

---

## Update Issues

### How to update Ava?

**Auto Update:**
Ava checks for updates hourly, auto-downloads and installs new versions.

**Manual Update:**
1. Visit GitHub Releases
2. Download latest APK
3. Install over old version

### Settings lost after update?

Settings are stored in app data, normal updates won't lose them. If lost:
1. Check if you uninstalled then reinstalled (clears data)
2. Reconfigure settings

---

## Other Issues

### How to restart service?

1. Go to **Settings** → **Voice Satellite**
2. Tap **Stop Service**
3. Wait a few seconds
4. Tap **Start Service**

### How to view logs?

Use ADB to view logs:
```bash
adb logcat | grep -i ava
```

### How to report issues?

1. Visit GitHub Issues
2. Describe the problem
3. Provide device info and logs
4. Attach screenshots (if any)

**GitHub Issues**: https://github.com/knoop7/Ava/issues

---

*Back to [Home](Home.md)*
