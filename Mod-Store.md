# Mod Store

The Mod Store installs and manages extension modules for Ava. Mods add new features, device-specific hardware support, and custom integrations, all without modifying Ava itself.

> **0.6.2** reorganized the store into **Catalog**, **Manage**, and **Updates** pages; added offline ZIP import; and improved catalog refresh with regional mirror routing. **0.6.7** adapted the Mod update footer to available width so author names are no longer squeezed out.

---

## Overview

Mods are lightweight Java modules that run inside Ava's process. They can expose new entities to Home Assistant, add device-specific hardware controls, or extend Ava with entirely new capabilities like AI assistants and Zigbee gateways.

**What Mods Can Do:**
- Add support for special hardware devices (smart screens, smart speakers, LED controllers)
- Expose sensors, switches, buttons, and text entities to Home Assistant
- Add GPIO, system interface, and service call capabilities
- Extend device attributes and automation flows
- Add custom Ava interaction logic
- Integrate open-source components like AI assistants and Zigbee coordinators

**Two categories of mods:**
- **Device Support** — hardware-specific mods for particular devices or chip platforms
- **Features** — general-purpose mods that work on any compatible Android device

---

## Access the Mod Store

1. Go to **Settings** -> **Advanced** -> **Mod Store**
2. Browse available mods
3. Install, enable, disable, or manage mods

---

## Mod Store Interface (0.6.2)

The Mod Store is now split into three pages:

| Page | Description |
|------|-------------|
| **Catalog** | Browse the online catalog of available mods and install new ones. |
| **Manage** | View, configure, enable/disable, import from ZIP, or uninstall mods already on the device. |
| **Updates** | Check for and install new versions of installed mods. |

Installed mods are loaded from the local registry first, while online catalog refresh now has its own loading state. Even when a device is offline, the network is slow, or the store is temporarily unavailable, you can immediately open **Manage** and enable, disable, or configure your existing mods.

---

## Managing Mods

### Install a Mod
1. Go to **Settings** -> **Advanced** -> **Mod Store**
2. Find the mod in the **Available** list
3. Tap to download
4. The voice service will restart to apply changes

### Enable / Disable
1. Find the mod in the **Installed** list
2. Tap **Enable** or **Disable**
3. The voice service restarts to apply changes

### Update
1. Tap **Update** on an installed mod when a new version is available
2. The voice service restarts to apply changes

### Uninstall
1. Find the mod in the **Manage** page
2. Tap the mod → **Uninstall**
3. Confirm deletion

---

## Import a Mod from ZIP (0.6.2)

You can install or update a mod from a local ZIP file without any network connection.

1. Go to **Settings → Advanced → Mod Store → Manage**
2. Tap **Import mod**
3. Select a ZIP file from the device
4. Ava validates the package and installs/updates the mod

The importer validates the package contents and accepts packages whose files are either at the ZIP root or inside one top-level folder. Importing the same mod ID again replaces the existing files while preserving its enabled state and configuration, then continues through the normal permission check and voice-service restart flow.

Local import is independent from the online store: it never reads the online catalog and is not blocked when the store fails to load. Imported mods stay independently managed and are not taken over by automatic store updates.

---

## Mod Configuration

Some mods have configurable options. After installing a mod:
1. Find the mod in the **Installed** list
2. Tap **Manage**
3. Configure available options
4. If no options are available, "This module has no configurable options" is shown

Configuration options include toggles, text fields, number inputs, and dropdown selectors. Changes take effect after the voice service restarts.

---

## Permissions

Some mods require additional permissions:
- If a mod requires a permission that hasn't been granted, it cannot be enabled
- If permission is denied permanently, open app settings and allow the required permission for that module
- Some mods require ADB or root access for hardware-level operations

---

## Regional Catalog Routing (0.6.2)

In Chinese- and Russian-language environments, catalog refresh tries several GitHub mirror routes concurrently and selects the first successful connection. Subsequent mod downloads reuse that route, fail over through the other mirrors if necessary, and finally fall back to GitHub directly. This reduces long waits at the loading state and interrupted downloads in regions where GitHub access is less reliable.

Other languages prefer GitHub directly with the same mirror fallback.

## Headless Control

Mods can be enabled, disabled, and reloaded via ADB broadcast without opening the Ava UI:

```bash
# Enable a mod
adb shell am broadcast -a com.example.ava.ACTION_SET_MOD_ENABLED --es mod_id echo_dot_led --ez mod_enabled true

# Reload all enabled mods
adb shell am broadcast -a com.example.ava.ACTION_RELOAD_MOD
```

See [Mod Development](Mod-Store-Development) for full broadcast reference.

---

## Topics

| Topic | Description |
|-------|-------------|
| [Mod Catalog](Mod-Store-Catalog) | All available mods with detailed descriptions, configurations, and use cases |
| [Mod Development](Mod-Store-Development) | Complete developer guide — manifest spec, entity types, manager API, voice pipeline, conversation engine, device hooks, build, publishing |

---

## FAQ

### Mod Store shows no mods?
1. Wait for the catalog page to finish its own refresh, or swipe down to refresh
2. Check network connection
3. If the store is unreachable, open **Manage** to work with already-installed mods or import from ZIP
4. Mods may not be available for your device

### Mod installation failed?
1. Check network access; in zh/ru regions, Ava will try mirrors automatically
2. Check repository URL
3. Check module configuration
4. Try again later

### Can I install a mod without internet?
Yes. In **Mod Store → Manage → Import mod**, select a valid mod ZIP from the device. See [Import a Mod from ZIP](#import-a-mod-from-zip-062) above.

### Mod won't enable?
1. Check if the mod requires additional permissions
2. Grant the required permission
3. If permission was denied permanently, open app settings and allow it
4. Some mods require root or ADB provisioning

### Mod won't load on Android 14+? (0.7.3 fix)
Android 14+ refuses to load writable DEX/JAR files. 0.7.3 fixes this: JARs are marked read-only immediately after writing, checked again before loading, and existing installations are automatically repaired. If a mod was installed on an older Android version and stops loading after a system update to 14+, simply re-enable it — Ava repairs the permissions automatically.

### Voice service restarts after mod changes?
This is expected. After enable, disable, or update, the voice service restarts automatically to apply changes. This ensures the mod is properly loaded or unloaded.

### Can I write my own mod?
Yes. See [Mod Development](Mod-Store-Development) for the complete developer guide. Source code, build scripts, and examples are at [https://github.com/knoop7/ava-mods](https://github.com/knoop7/ava-mods).

### Can a mod take the wake instead of Home Assistant?
Yes, on an Ava build **after 0.7.6**. Stock 0.7.6 cannot. `wake_detected` cannot either — it only notifies, and it fires before Chorus chooses a winner.

1. Put `"conversation_engine": true` in the mod ZIP and implement `onWakeOffered`.
2. Enable the mod. Keep **Claim winning wakes** off until you mean to test — off leaves Home Assistant voice mode unchanged.
3. After this device **wins** Chorus, Ava calls `onWakeOffered`. Return `true` to skip Home Assistant. Return `false` to let Home Assistant start.
4. When your engine finishes **or** fails, call `releaseWake(token)` so wake listening comes back. If Ava calls `onWakeRevoked`, stop your recorder and do not release — that token is already dead.

Step-by-step, including the sample ZIP: [How to use it](Mod-Store-Development#how-to-use-it).

---

*Back to [Home](Home)*
