# Ava Wiki

Welcome to the Ava Pro documentation center.

**Ava Pro** is an Android voice assistant app based on the ESPHome protocol, turning your Android device into a smart voice satellite for Home Assistant. Compatible with **Android 5-16**.

Whether setting up a first voice satellite or fine-tuning a multi-device smart home, everything needed is right here.

---

## **Core**

The foundation. Every Ava install uses these.

- **[Quick Start](Quick-Start)** — Install, connect to HA, first voice test
- **[System Requirements](System-Requirements)** — Supported devices, Android 5-16, languages
- **[Voice Control](Voice-Control)** — Wake words, wake modes, on-device language engine, voiceprint, audio events
- **[Touch Pad](Touch-Pad)** — Finger pad over a wall dashboard, record/replay slots (0.7.6+)
- **[Home Launcher](Home-Launcher)** — Optional Android desktop: multi-page workspace, widgets, icon packs, wallpaper, kiosk app filter (0.6.0+)
- **[Home Screen Widgets](Home-Screen-Widgets)** — 8 Android home screen widgets: Sensor, Music, Dark Mode, Restart, Service, Network, Title & Description
- **[Browser](Browser)** — HA dashboard overlay; system WebView is the default path (0.7.4), Gecko remains an escape pod
- **[Screensaver](Screensaver)** — Dawn magazine, web/image, Dream Clock StandBy/flip, Smart Screensaver Exit (0.7.7)
- **[Floating Windows](Floating-Windows)** — Dream Clock, Vinyl Cover, overlay escape from the shade (0.7.6)
- **[Notification Scenes](Notification-Scenes)** — 90+ built-in scenes, scene library with banner styles and icon picker (0.6.9), custom scene JSON, timer/alarm
- **[Quick Entity](Quick-Entity)** — 6-slot Stream Deck panel, HA real-time slot switching
- **[Sensors](Sensors)** — Light, magnetic, ambient noise, battery, proximity, diagnostics
- **[Backup](Backup)** — Export/import, plus LAN clone with a six-digit pairing code (0.7.5)

---

## **Optional Modules**

Add these when you want extra capabilities.

- **[Sendspin](Sendspin)** — Music Assistant multi-room sync, Opus/PCM/FLAC, MA WebSocket console (0.6.8), sync delay calibration (0.6.9)
- **[Bluetooth](Bluetooth)** — Presence detection, BLE proxy/gateway, Bermuda
- **[Voice Messages & Calls](Voice-Messages-Calls)** — LAN intercom, voice messages, live calls
- **[Music Playback](Music-Playback)** — Media player entity, TTS, vinyl cover, synced lyrics, five-band EQ (0.6.5), karaoke lyrics (0.6.6)
- **[Camera](Camera)** — Snapshot/video, face detection, gender detection, screensaver layer camera view (0.6.9)
- **[Screen Control](Screen-Control)** — Brightness sync, force orientation, display resolution
- **[Home Passcode](Home-Passcode)** — 4/6-digit passcode for Home or Settings, brute-force lockout, shuffled keypad (0.6.0+)
- **[Intent Launcher](Intent-Launcher)** — Remote Android intent execution from HA
- **[ADB Commands](ADB-Commands)** — Broadcast actions, shell commands, provisioning scripts, kiosk setup, ADB Control Gate (0.7.3)
- **[Mod Store](Mod-Store)** — Extension modules, install/enable/update/uninstall
- **[Ava Fleet](Ava-Fleet)** — Multi-device management console: device wall, ADB host, scrcpy, settings editor, file/app management (0.6.1+)


---

## **0.7.3 Features**

New capabilities introduced in 0.7.3.

- **[Chorus Wake](Chorus-Wake)** — Multi-device wake arbitration: one phrase, one best answer
- **[ESPHome Encryption](ESPHome-Encryption)** — Noise NNpsk0 encrypted voice-satellite connections
- **[HA Direct Connection](HA-Direct-Connection)** — Live entity-state streaming over WebSocket with ESPHome fallback
- **[Floating App Window](Floating-Windows#floating-app-window-073)** — Apps open in a draggable, resizable window over the dashboard
- **[Camera Vision](Mod-Store-Catalog#camera-vision-073)** — Face/gesture/QR/barcode sensing hub mod with screensaver person wake

---

## **0.7.4 Features**

Old-tablet dashboard work. System WebView is the default compatibility path.

- **[Browser compatibility layer](Browser#system-webview-is-the-default-path-074)** — Syntax lowering and polyfills down to Chromium 69; Gecko pack optional
- **[Wake Strict+ / Max](Voice-Control/Wake-Word-Engines#strict-and-max-074)** — Extra confirmation past the engine ceiling
- **[Bayesian occupancy](Sensors#bayesian-occupancy-fusion-074)** — Face, motion, touch, vibration, proximity, voiceprint fused on-device

---

## **0.7.5 Features**

A new tablet can inherit an existing house. Wake can learn the room. A button can replace the phrase.

- **[Clone](Backup#clone-075)** — Six-digit LAN pairing; credentials stay off by default
- **[Wake learning](Voice-Control/Wake-Word-Engines#wake-learning-075)** — On-device positives/negatives; publishes only after cross-validation
- **[Wake mode](Voice-Control#wake-mode-075)** — Voice / Button / Hybrid D-handle
- **[TTS auto gain](Voice-Control/Text-to-Speech#ambient-auto-gain-075)** — Spoken volume rises with room noise, never below the slider
- **[Dream Clock StandBy](Floating-Windows#dream-clock)** — Full-bleed analog and flip face, 52 themes

---

## **0.7.6 Features**

One app, a complete spoken assistant — plus a pad so the glass stays clean.

- **[LLM language engine](Voice-Control/LLM-Language-Engine)** — Local or OpenAI-compatible understanding; each step reports whether it actually finished
- **[Touch Pad](Touch-Pad)** — Pointer overlay, five recorded automations, no root
- **[Overlay escape](Floating-Windows#overlay-escape-notification)** — One shade row per trapping fullscreen layer
- **[Conversation engine seat](Mod-Store-Development#conversation-engine-api)** — Opt-in ZIP claim after Chorus, before HA (builds after 0.7.6)

---

## **0.7.7 Features**

The moves that were already being said, lined up.

- **[Clock times and reminders](Voice-Control/LLM-Language-Engine#clock-times-countdowns-alarms-077)** — Length vs clock face; HA task-event entities
- **[Smart Screensaver Exit](Screensaver#smart-screensaver-exit-077)** — Scenes sit on the screensaver; idle timer rules
- **[Finished speaking detection](Voice-Control/LLM-Language-Engine#voice-configuration-around-the-engine)** — Aggressive / Default / Relaxed, synced with HA
- **[Echo Show brightness](Mod-Store-Catalog#echo-show-support)** — With the Echo Show mod, 0 is off and 1 is the dimmest lit step

---

## **Advanced**

For power users. Tuning, permissions, troubleshooting.

- **[Permissions](Permissions)** — Shizuku, Root, Device Admin, ADB permission grants
- **[Updates](Updates)** — In-app stable updater, HA Update entity, SHA-256 verification, Software Update Center with cover art (0.6.4-0.6.9)
- **[Privacy](Privacy)** — Telemetry, Android overlay security model, how to opt out
- **[FAQ](FAQ)** — Troubleshooting: connection, voice, display, brand-specific issues

---

## **Links**

[GitHub](https://github.com/knoop7/Ava-Pro) | [Original Project](https://github.com/brownard/Ava) | [Home Assistant](https://www.home-assistant.io/) | [ESPHome](https://esphome.io/) | [Music Assistant](https://music-assistant.io/) | [Shizuku](https://github.com/RikkaApps/Shizuku) | [Ava Mods](https://github.com/knoop7/ava-mods)
