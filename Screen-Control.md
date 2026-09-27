# Screen Control

Ava provides screen control features including brightness, orientation, keep screen on, and display resolution adjustment.

---

## Overview

Screen control features allow you to manage the display remotely from Home Assistant or locally from Ava settings.

---

## Keep Screen On

Prevent the screen from dimming or turning off. When a browser or screensaver page is visible, the screen stays awake as long as the page is present.

### How to Enable

1. Go to **Settings** -> **Device Controls** -> **Display**
2. Turn on **Keep Screen On**

### Browser Keep Screen On (0.6.5)

The Web screensaver, when active as a resident page, also keeps the screen on while it is visible. The page is released only when the screensaver is disabled, Ava exits, or its service ends.

---

## Screen Brightness

Sync screen brightness bidirectionally between Ava and Home Assistant.

### How to Enable

1. Go to **Settings** -> **Device Controls** -> **Display**
2. Turn on **Screen Brightness**
3. Brightness syncs bidirectionally with HA

### Home Assistant Control

```yaml
service: number.set_value
target:
  entity_id: number.your_device_name_screen_brightness
data:
  value: 128  # 0-255
```

### Pure-Black Overlay Fallback (0.7.3)

On devices without Root or Shizuku, Ava cannot write system brightness directly. 0.7.3 adds a **pure-black low-brightness overlay fallback** — instead of changing the system brightness, Ava draws a translucent black overlay over the active window to dim the display. This changes only the active window's perceived brightness, never the system brightness setting. The overlay no longer fights the window that is already in front (0.7.3 / 0.7.4).

This means brightness control works on devices that previously had no option at all — no root, no Shizuku, just a working overlay.

---

## Screen Power Controls

Show screen toggle and screen lock entities in Home Assistant.

### How to Enable

1. Go to **Settings** -> **Device Controls** -> **Display**
2. Turn on **Screen Power Controls**

### Home Assistant Entities

| Entity | Description |
|--------|-------------|
| `switch.your_device_name_screen_toggle` | Toggle screen on/off |
| `switch.your_device_name_lock_screen` | Lock display |

### Lock Screen Without Root

Ava can lock the screen without root using Device Admin. See [Permissions](Permissions) for setup.

---

## Force Orientation

Lock screen orientation to portrait, landscape, or follow system.

### How to Enable

1. Go to **Settings** -> **Device Controls** -> **Display**
2. Turn on **Force Orientation**
3. Choose orientation mode

| Mode | Description |
|------|-------------|
| Portrait | Lock to portrait |
| Landscape | Lock to landscape |
| Follow System | Use system setting |

---

## Display Resolution

Adjust display resolution (requires ADB or Shizuku).

### How to Set

1. Go to **Settings** -> **Device Controls** -> **Display**
2. Find **Display Resolution**
3. Set the desired resolution

> **Note:** This requires WRITE_SECURE_SETTINGS permission. Use Shizuku or ADB to grant. If it fails, authorize WRITE_SECURE_SETTINGS.

---

## Display Scale

Adjust the display scale. Lower value shows more content.

### How to Set

1. Go to **Settings** -> **Device Controls** -> **Display**
2. Find **Display Scale**
3. Adjust the slider

### Settings UI scale (0.7.3)

A second slider lives on **Ava Settings → Advanced → Settings style**: **Display scale** 75%–200% in 5% steps. Density, dp, and layout breakpoints move together, so a white-label panel that reports a huge dp width no longer renders every control physically tiny. 100% is the untouched context. Ava offers the slider once when the reported configuration is outside the design envelope.

### Echo Show screen off (0.7.7)

Echo Show 8 (1st gen) wrote display-off as brightness **1** ([#228](https://github.com/knoop7/Ava-Pro/issues/228)). With the [Echo Show](Mod-Store-Catalog#echo-show-support) mod installed, HA brightness **0** is screen off and **1** is the dimmest step that still lights. The mod’s `getMinBrightness` is the lowest **on** brightness; `setScreenPower` runs after Ava’s own shell fails.

See [Mod Development](Mod-Store-Development) device hooks for `getMinBrightness` / `setScreenPower`.

---

## Auto Unlock

Auto-unlock the swipe lock (experimental).

### How to Enable

1. Go to **Settings** -> **Device Controls** -> **Display**
2. Turn on **Auto Unlock Swipe Lock**

---

## Settings Summary

| Setting | Location | Description | Default |
|---------|----------|-------------|---------|
| Keep Screen On | Display | Prevent screen from dimming | Off |
| Screen Brightness | Display | Sync brightness bidirectionally | Off |
| Screen Power Controls | Display | Show screen toggle and lock in HA | Off |
| Force Orientation | Display | Lock screen orientation | Off |
| Orientation Mode | Display | Portrait/Landscape/Follow System | Follow System |
| Display Resolution | Display | Adjust resolution (requires ADB) | - |
| Display Scale | Display | Lower shows more content | - |
| Auto Unlock | Display | Auto-unlock swipe lock | Off |

---

## FAQ

### Brightness not syncing?

1. Enable Screen Brightness in settings
2. Check WRITE_SETTINGS permission
3. Check if device supports brightness control

### Screen won't lock?

1. Enable Screen Power Controls
2. Set up Device Admin for lock without root
3. Or use Shizuku/Root for lock control

### Display resolution change failed?

1. This requires WRITE_SECURE_SETTINGS permission
2. Set up Shizuku (recommended) or ADB
3. See [Permissions](Permissions) for setup guide

### Force orientation not working?

1. Enable Force Orientation
2. Choose the desired mode
3. Some devices may override orientation settings

---

*Back to [Home](Home)*
