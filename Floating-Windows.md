# Floating Windows

Floating windows overlay on top of any app, displaying clocks, weather, notifications, and music controls while a full-screen HA dashboard is visible.

> Floating windows overlay the [Home Launcher](Home-Launcher) desktop and the [Browser](Browser) layer alike. The launcher hosts the app grid and widgets; floating windows are the always-visible chrome on top.

---

## Overview

This is what makes Ava visually unique. Floating windows overlay on top of any app - display a full-screen HA dashboard while still seeing clock, weather, and notifications overlaid on top.

Other apps force you to choose: dashboard or clock. With Ava, you get both.

**Features:**
- Always visible - overlays on any app, including full-screen browsers
- HA control - remotely toggle each window from Home Assistant
- Non-intrusive - designed to complement, not block the main interface
- Global overlay back control (0.5.4+) - auto-hiding oval back button on all fullscreen overlays

### Global Overlay Back Control

In Weather, Dream Clock, Minimal Clock, and Quick Entities, a light tap on the screen reveals a floating oval back button at the top edge. It auto-hides after a few seconds of inactivity. One tap returns you to the main dashboard or exits the current overlay.

This is especially critical for Facebook Portal, tablets, and wall-mounted panels running 24/7, where browser overlays and fullscreen layers previously trapped the user with no obvious escape path.

### Overlay escape notification

While any **touchable fullscreen** overlay is up (browser, Simple Clock, Dream Clock, weather, Quick Entity, expanded media player, fullscreen notification scene, voice message, inbound voice playback, light-switch reminder, satellite setup tip, Web screensaver, AI page, floating app windows, or the screen-blank plate), Ava posts one **Overlay escape** notification per layer, titled and described for that overlay.

Pull down the system shade and tap that row or **Exit** to close that overlay. Home Assistant `*_display` switches stay in sync. Each row is silent and ongoing; it disappears when that overlay is gone. The ADB command without extras still closes every trapping overlay at once.

This is the shade-side backup for the on-screen Back control. Small layers that cannot trap the panel (voice FAB, captions, wake ripple, volume HUD, notification banner, touch pad) do not raise it.

Android 5–7 posts a legacy notification (no channel). Android 8–12 uses the Overlay escape channel. Android 13–16 also needs notification permission. Android 16 requests a promoted ongoing row so the command stays near the top of the shade.

ADB (same command as the notification action):

```bash
adb shell am broadcast -a com.example.ava.ACTION_EXIT_FULLSCREEN_OVERLAYS
```

---

## Available Floating Windows

| Window | Description | Settings Location |
|--------|-------------|-------------------|
| Dream Clock | Elegant analog clock | Interaction -> Scenes |
| Simple Clock | Minimal digital clock | Interaction -> Scenes |
| Vinyl Cover | Rotating record cover when playing music | Interaction -> Playback |
| Floating Subtitle | Shows what you said and AI responses | Interaction -> Interface |
| Weather Overlay | Immersive weather UI | Interaction -> Scenes |
| Light Switch Overlay | Beautiful reminder when controlling lights by voice | Interaction -> Interface |
| Quick Entity Panel | Stream Deck style entity control panel | Interaction -> Interface |

### Voice Orb Reply Captions (0.6.7)

After Ava wakes, recognition and response text now appears like a restrained caption below the voice orb. It finds a suitable position in portrait and landscape, stays within three lines, and changes more gently. There is no large panel covering the dashboard, and the text no longer competes with the sound animation along the bottom.

### Voice Orb Expressions (0.6.9)

The voice orb can show happy eyes for good news and different expressions for an apology or an important warning. During a long answer, the expression can change as the captions move to the next page. The eyes change during a blink while the orb color stays steady. The text is evaluated directly on the device.

### Captions on a small screen (0.7.7)

Dynamic captions use a larger size on small screens, with space between the orb and the words. Button-mode replies do not flash a black floor under the caption; the full-screen gradient stays off until the wake orb needs it (0.7.5).

The round microphone stays where it is when a notification scene is already above it, or when an app has already shrunk to a floating window.

---

## Dream Clock

An elegant analog clock floating window. Path: **Ava Settings → Screensaver → Dream Clock** (also under Interaction → Scenes).

### How to Enable

1. Go to **Settings** -> **Interaction** -> **Scenes**
2. Turn on **Dream Clock**

### StandBy and flip (0.7.5)

Two families:

- **Mechanical** — the original circular analog, chosen only in Settings
- **StandBy** — a full-bleed analog page and a flip page. Swipe **up or down** on the overlay to switch. Hours, minutes, and optional seconds flip independently. Hiding seconds stretches the hour and minute cards. Swipe **left or right** through 52 themes (Obsidian, Porcelain, Aurora, …). 12-hour time and League Gothic or system fonts are optional.

The flip page can run a local countdown: 5, 10, or 25 minutes. A custom duration appears only after a Home Assistant `timer.*` is bound. Zero can play an alarm; a tap on the clock stops it.

`select.dream_clock_flip_style` can be published so a Home Assistant choice applies immediately, and a swipe on the device writes back. An optional switch shows or hides the overlay remotely.

Spoken **“set ten minutes”** / **“how long is left”** land on this flip countdown — see [clock times](Voice-Control/LLM-Language-Engine#clock-times-countdowns-alarms-077).

### Theme lock (0.7.7)

On a wall, a sideways swipe changes the theme while a timer is still running. After the **lock**, theme swipes fold away and the timer stays. Full-bleed and flip still switch inside this clock’s own settings, with a short overlap on the face. The four timer buttons are taller, with a haptic on each press. The round pause button is larger, and the clock behind it dims a step.

Smart AOD fades a dark cover after idle; taps through 85% depth still hit the clock, and a first tap above that only wakes. The settings button can be locked with a long press so it no longer appears.

**0.7.7:** Dream Clock sits above the browser. Layers follow Ava’s own orientation, not the activity behind them.

### Home Assistant Control

```yaml
# Show
service: switch.turn_on
target:
  entity_id: switch.your_device_name_dream_clock_display

# Hide
service: switch.turn_off
target:
  entity_id: switch.your_device_name_dream_clock_display
```

---

## Simple Clock

A minimal digital clock floating window.

### How to Enable

1. Go to **Settings** -> **Interaction** -> **Scenes**
2. Turn on **Simple Clock**

### Double Tap Toggle

Enable **Double Tap Toggle** to double tap the bottom area to hide or show the clock, mapped to the HA entity.

### Home Assistant Control

```yaml
# Show
service: switch.turn_on
target:
  entity_id: switch.your_device_name_simple_clock_display

# Hide
service: switch.turn_off
target:
  entity_id: switch.your_device_name_simple_clock_display
```

---

## Vinyl Cover

Rotating record cover displayed when playing music.

### How to Enable

1. Go to **Settings** -> **Interaction** -> **Playback**
2. Turn on **Home Assistant Media Controls** or **Music Assistant Media Controls**
3. Set the HA Media Player entity ID for album art

See [Music Playback](Music-Playback) for details.

---

## Floating Subtitle

Shows what you said and Ava's AI response on screen as a floating subtitle.

### How to Enable

1. Go to **Settings** -> **Interaction** -> **Interface**
2. Turn on **Floating Subtitle**

---

## Weather Overlay

An immersive weather UI showing real-time weather information.

### How to Enable

1. Go to **Settings** -> **Interaction** -> **Scenes**
2. Turn on **Weather Display**
3. Set the **Weather Entity** (e.g., `weather.home`)

### Display Content

- Temperature
- Weather condition (sunny, cloudy, rain, etc.)
- Humidity
- Wind direction and speed
- Air quality
- Pressure

### Home Assistant Control

```yaml
# Show
service: switch.turn_on
target:
  entity_id: switch.your_device_name_weather_display

# Hide
service: switch.turn_off
target:
  entity_id: switch.your_device_name_weather_display
```

---

## Light Switch Overlay

Shows a beautiful reminder when you control lights by voice.

### How to Enable

1. Go to **Settings** -> **Interaction** -> **Interface**
2. Turn on **Light Switch Button Overlay**

### Voice Feedback Colors

Customize glow and ripple colors for each wake word:
- Custom color picker
- Default green (Wake Word 1) / blue (Wake Word 2)
- 7 rainbow presets (red through purple)

---

## Quick Entity Panel

A Stream Deck style entity quick control panel. See [Quick Entity](Quick-Entity) for details.

---

## Settings Summary

| Setting | Location | Description |
|---------|----------|-------------|
| Dream Clock | Interaction -> Scenes | Show analog clock |
| Simple Clock | Interaction -> Scenes | Show digital clock |
| Weather Display | Interaction -> Scenes | Show weather overlay |
| Vinyl Cover | Interaction -> Playback | Show music cover |
| Floating Subtitle | Interaction -> Interface | Show conversation text |
| Light Switch Overlay | Interaction -> Interface | Show light control reminder |
| Quick Entity Panel | Interaction -> Interface | Show entity control panel |

---

## Floating App Window (0.7.3)

A wall-mounted tablet is a Home Assistant dashboard, but it is also an Android device. Checking a delivery, replying to a message, opening a calculator, watching a camera, scanning a QR code — these should not bury the dashboard underneath.

0.7.3 lets selected apps open in a **draggable, resizable floating window** instead of fullscreen. The dashboard keeps refreshing underneath, the window floats on top, and neither gets in the other's way.

### How It Works

This is **not** Android's native freeform multi-window. Native freeform is gated by system version, vendor customization, and desktop-mode toggles — most tablets simply do not support it or ship with a broken implementation. Imagine a user named Alex who tried every "freeform window" app on the Play Store: none worked on his white-label wall tablet. Ava Pro solves this differently.

On Android 10+, Ava creates an independent virtual display, mirrors the target app's video with hardware-decoded H.264 straight onto a floating TextureView, and forwards touch events back verbatim over a control channel. To the target app it is just a normal screen; to the user it is a real window floating over the dashboard.

On Android 7–9, where virtual displays are unavailable, Ava falls back to the system's native freeform windowing mode — the same proven technique used by open-source Taskbar-style launchers, ported to reuse Ava's Shizuku/root shell.

### Usage

- Drag the title bar to move the window
- Drag the bottom-right corner to resize
- Window position and size are remembered for next time
- One window at a time — globally unique, never stacks

### Scenarios

| Scenario | What happens |
|----------|-------------|
| Doorbell rings | A camera window floats up over the dashboard — see who it is without switching away |
| Cooking | A recipe app floats beside the temperature card |
| Homework | A calculator floats while the dashboard's light controls stay untouched |
| QR code | Scan, check a tracking number, reply to a message — all without leaving the desktop |

### Requirements

| Requirement | Detail |
|-------------|--------|
| Permission | Shizuku (ADB mode) or Root |
| Android version | 7.0+ (best on 12L+) |
| Fallback | When requirements are not met, or the mirror cannot start, apps open fullscreen or the system window — never blocks |

Position and size survive rotation (0.7.3). A three-finger pinch on the [touch pad](Touch-Pad) resizes the window (0.7.6).

### Layers follow Ava (0.7.7)

Floating layers use **Ava’s** orientation, not the portrait or landscape of whatever is behind them. When several layers stack, Back stays on the **top** layer. Dream Clock sits above the browser.

A cold start no longer hides overlay Back when weather binds after Dream Clock (0.7.5).

Settings chrome waits about **10 seconds** after the last touch before it folds away (0.7.5).

---

### Setup

1. In the **Minimal Launcher** app picker, tag an app with the window icon
2. The next time that app is launched, it opens in a floating window

Path: **Ava Settings → Service features → Minimal Launcher → App picker**

---

## FAQ

### Floating windows not showing?

1. Check overlay permission
2. Enable the specific floating window in settings
3. Try restarting service
4. Check if another overlay is blocking

### Weather overlay shows no data?

1. Set the Weather Entity in settings (e.g., `weather.home`)
2. Check if the entity exists in Home Assistant
3. Check network connection

### Dream Clock / Simple Clock overlap?

Only one clock should be enabled at a time. Disable one if both are showing.

### Floating app window not working?

1. Confirm Shizuku is running (ADB mode) or root is granted
2. Confirm Android 7.0 or newer
3. On Android 7–9, a one-time reboot may be needed after first enable
4. If the virtual display can't come up (some SELinux-enforcing devices), Ava falls back to freeform or fullscreen automatically

---

*Back to [Home](Home)*
