# Browser

The built-in browser lets you display web pages inside Ava, such as Home Assistant dashboards. It supports two render engines: System WebView and GeckoView.

> Looking for the Android desktop itself (app grid, widgets, wallpaper)? See [Home Launcher](Home-Launcher). The browser is the overlay layer that sits on top of the launcher.

> **0.6.2** added a configurable edge sidebar with Web Console, HTTP Page Boost for plain-HTTP pages, and Gecko engine install/crash fixes.

> **0.6.4** adds **Dual Pages**: two live, independently focused System WebViews on one screen with an adjustable split. **0.6.5** made the Web screensaver a truly resident page, added HA Kiosk sidebar toggle, and improved Dual Pages empty-space handling. **0.6.6** expanded WebView Health Steward with entity filtering and dormant quieting. **0.6.7** added incremental rest steps, dual-page cold-start settling, and ERR_UNSAFE_PORT fix. **0.6.8** separated WebView Health Steward into three independent controls, added dashboard outage recovery, and introduced entity filtering with passthrough card types. **0.7.3** added graded WebView performance scheduling with three HA-selectable tiers (High / Adaptive / Power saver), preserved `?kiosk`, `hide_header`, and `hide_sidebar` query parameters merging with Ava's built-in kiosk mode, and fixed HLS playback startup crash. **0.7.4** moved the compatibility layer into the **system WebView** (default path). **0.7.6** tightened Health Steward to the current page and added an [overlay escape](Floating-Windows#overlay-escape-notification) row for the browser. **0.7.7:** shade row, sidebar, and HA display switch are the same hidden/shown state; Reload tears the view down and brings it back.

---

## Overview

The browser is a full-screen overlay that can display any web content on top of Ava.

**Main Uses:**
- Display Home Assistant dashboards
- Display custom control panels
- Display information websites
- Kiosk mode for old devices

---

## Comparison with Other Kiosk Browsers

Ava's browser takes a different architectural approach from standalone kiosk browsers like [Fully Kiosk Browser](https://www.fully-kiosk.com/) and [WallPanel](https://github.com/TheTimeWalker/wallpanel-android). They are designed for different scenarios and can complement each other.

### Architectural Differences

| Aspect | Ava | Fully Kiosk | WallPanel |
|--------|-----|-------------|-----------|
| **Rendering layer** | `SYSTEM_ALERT_WINDOW` overlay (Service) | Full-screen Activity | Full-screen Activity |
| **Process model** | Runs inside voice satellite process | Standalone process | Standalone process |
| **Voice integration** | Native, same process | Separate app | Separate app |
| **Overlay layers** | Multi-layer, `OverlayZOrderCoordinator` manages z-order | Single layer | Single layer |
| **Lifecycle** | Hide/show without destroying renderer | Activity lifecycle | Activity lifecycle |
| **HA communication** | ESPHome protocol (persistent TCP + protobuf) | REST API (HTTP polling) | MQTT or HTTP |
| **Latency** | Sub-100ms (push) | 1-5s (poll) | 1-5s (poll) |

### Different Design Goals

**Fully Kiosk** is a mature general-purpose kiosk browser. It excels at:
- App lockdown and MDM features (restrict apps, disable settings, kiosk mode)
- Motion detection and camera-based wake
- Multi-device fleet management with volume licensing
- Simple install-and-go setup

**WallPanel** was a community-driven kiosk browser with MQTT/HTTP control. It has been archived since May 2025 and is no longer maintained.

**Ava** is a voice satellite first, with a browser as one of its overlay layers. It is designed for the HA-native wall panel scenario where voice, dashboard, notifications, and floating widgets coexist on one device.

### Overlay vs Activity

Fully Kiosk and WallPanel use a full-screen **Activity**. The browser owns the entire screen, and backgrounding destroys the renderer.

Ava uses `WindowManager.addView()` with `TYPE_APPLICATION_OVERLAY` inside a `Service`. The browser is one layer among many. Hiding it does not destroy the renderer, and other overlays (notification scenes, floating clock, weather, Quick Entity) can appear on top without reloading the page.

This is not inherently better or worse, it is a trade-off:
- **Activity approach** (Fully Kiosk): Simpler, more isolated, better for pure kiosk lockdown
- **Overlay approach** (Ava): Enables multi-layer coexistence, better for integrated HA panels with voice and notifications

### Communication Protocol

| Feature | Ava (ESPHome) | Fully Kiosk (REST) | WallPanel (MQTT/HTTP) |
|---------|---------------|---------------------|------------------------|
| **State push** | Real-time, persistent TCP | Polled every 30s | Polled every 5-30s |
| **Command execution** | Milliseconds | Seconds (poll interval) | Seconds (poll interval) |
| **Encoding** | Protobuf (binary, compact) | JSON | JSON |
| **Encryption** | Native API encryption | Typically plaintext LAN | Typically plaintext LAN |
| **HA integration** | One ESPHome device, all entities | Separate integration + password | Separate MQTT discovery |

Ava uses ESPHome because it is a voice satellite, the ESPHome protocol is required for voice anyway. The browser control rides on the same persistent connection. Fully Kiosk and WallPanel use REST/MQTT because they are standalone apps without a voice protocol requirement.

### Dual Engine Strategy

| Feature | Ava | Fully Kiosk | WallPanel |
|---------|-----|-------------|-----------|
| **Default engine** | System WebView | System WebView | System WebView |
| **Fallback engine** | GeckoView pack (separate APK) | None | None |
| **Old device support** | Install Gecko pack for modern engine | Depends on system WebView | Depends on system WebView |

On Android 5-7 devices without Play Services, the system WebView may be outdated. Ava offers an optional GeckoView engine pack that bundles a modern Gecko engine, updated independently. This is a complementary feature for old hardware, not a replacement for system WebView on newer devices.

### Dark Mode Sync

| Feature | Ava | Fully Kiosk | WallPanel |
|---------|-----|-------------|-----------|
| **Direction** | Bidirectional (HA <-> browser) | One-way (system -> browser) | One-way (system -> browser) |
| **Mechanism** | JS bridge + `themes_updated` subscription | CSS media query | CSS media query |
| **Feedback loop prevention** | 2-second debounce with suppression flags | N/A | N/A |

Ava's bidirectional sync exists because it runs inside the voice satellite process and can push theme changes back to HA. Standalone kiosk browsers communicate via polling and typically follow the system dark mode setting.

### Remote Commands

| Command | Ava | Fully Kiosk | WallPanel |
|---------|-----|-------------|-----------|
| **Navigate to URL** | Yes (instant) | Yes (polled) | Yes (polled) |
| **Reload page** | Yes (instant) | Yes (polled) | Yes (polled) |
| **Execute JS** | Yes (`eval` command) | No | No |
| **Clear cache** | Yes (instant) | Yes (polled) | Yes (polled) |
| **Set brightness** | Yes (instant) | Yes (polled) | Yes (polled) |
| **Set volume** | Yes (instant) | Yes (polled) | Yes (polled) |
| **Fill form field** | Yes (`fillInput` with CSS selector) | No | No |
| **Extract page content** | Yes (Readability.js) | No | No |
| **Show/hide browser** | Yes (no reload) | Yes (reloads on return) | Yes (reloads on return) |

The `eval` command allows injecting JavaScript from HA:

```yaml
service: text.set_value
target:
  entity_id: text.your_device_name_browser_command
data:
  value: '{"eval": "document.body.style.animation = ..."}'
```

### Overlay Coexistence

Ava can simultaneously display multiple overlay layers on one device:

| Layer | Can coexist with browser? |
|-------|---------------------------|
| Browser (WebView) | Base layer |
| Notification scene | Yes, appears on top |
| Floating clock | Yes, appears on top |
| Vinyl cover | Yes, appears on top |
| Weather overlay | Yes, appears on top |
| Quick Entity panel | Yes, appears on top |
| Wake ripple | Yes, appears on top |
| Screensaver (web/image) | Yes, replaces browser view |

Standalone kiosk browsers display one layer. For a clock overlay or notification popup, you would need a separate app. Ava's `OverlayZOrderCoordinator` manages all layers in one process.

### Screensaver

| Feature | Ava | Fully Kiosk | WallPanel |
|---------|-----|-------------|-----------|
| **Types** | Web page, image, Xiaomi wallpaper, clock | Image, clock | Image, clock |
| **Web page screensaver** | Yes, separate `ScreensaverWebViewService` | No | No |
| **Health monitoring** | 15s timeout, auto-recovery, 45min refresh | None | None |
| **Video compatibility** | Patches `HTMLVideoElement.play()` for AbortError | N/A | N/A |
| **Wake methods** | Proximity sensor | Motion detection | Motion/face detection |

### Tampermonkey / Userscripts

| Feature | Ava | Fully Kiosk | WallPanel |
|---------|-----|-------------|-----------|
| **Userscript support** | Yes (full GM API) | No | No |
| **Script management** | Built-in UI, install from URL/GreasyFork | N/A | N/A |
| **GM_xmlhttpRequest** | Yes (CORS-free) | N/A | N/A |
| **GM_addStyle** | Yes | N/A | N/A |
| **GM_getValue/GM_setValue** | Yes (persistent) | N/A | N/A |

Ava includes a userscript manager based on [Android-WebMonkey](https://github.com/warren-bank/Android-WebMonkey) for custom CSS/JS injection without modifying HA configuration.

### Complementary Use Cases

Ava and Fully Kiosk serve different needs and can even be used together:

| Scenario | Recommended |
|----------|-------------|
| **HA wall panel with voice + dashboard + notifications** | Ava |
| **Pure kiosk lockdown (restrict apps, disable settings)** | Fully Kiosk |
| **Multi-device fleet management** | Fully Kiosk (volume licensing) |
| **Old Android 5-7 device with outdated WebView** | Ava (GeckoView pack) |
| **Dashboard with floating clock, weather, notification overlays** | Ava |
| **Digital signage with motion detection wake** | Fully Kiosk |
| **HA-integrated dashboard with real-time control** | Ava |
| **Simple install-and-go kiosk** | Fully Kiosk |

If you already have Fully Kiosk deployed and want to add voice control and notification scenes, you can run Ava alongside it. Ava's overlay browser can display on top of Fully Kiosk, or you can use Fully Kiosk as the lockdown layer and Ava as the voice/notification layer.

---

## Render Engines

Ava supports two browser engines:

| Engine | Description | Use Case |
|--------|-------------|----------|
| System WebView | Uses Android system WebView | Most devices, lightweight |
| GeckoView | Mozilla Gecko engine pack | Old devices with outdated WebView |

### GeckoView Engine

GeckoView provides a modern browser engine for devices with outdated or missing system WebView.

**Setup:**
1. Go to **Settings** -> **Browser**
2. Select **GeckoView** as render engine
3. Tap to download the engine pack
4. When the install dialog appears, tap Install
5. Wait for installation to complete

**Notes:**
- Requires downloading the engine pack (separate APK)
- Supports arm64-v8a and armeabi-v7a
- Can check for engine updates and uninstall from settings
- If the engine pack is not installed, browser falls back to System WebView
- On low-RAM devices (1 GB), the engine pack download and decompression is heavy — if the main app crashes during install, stop the service briefly via ADB, then retry
- For manual Gecko browser control, recovery commands, and debug logcat, see [ADB Commands](ADB-Commands#gecko-engine-setup-android-7-kiosk-devices)

**Gecko Engine Installation & Crash Fixes (0.6.2):**
- The install task now keeps the APK and complete state until Android PackageManager confirms the engine package is visible. While the system installer is still pending, Ava no longer deletes the file early, reopens the installer, or treats the same APK as a new installation task.
- Show, hide, and refresh commands between the main application and Gecko package are coalesced over short intervals. GeckoView initialization is no longer interrupted by continuous SHOW/HIDE state feedback, and recovery after an unexpected package exit now uses backoff. This fixes `libxul.so` crashes and restart loops triggered by command storms.
- The engine settings page also gains install-progress recovery, update checks, and uninstall controls.
- Android 11+ can reliably detect the standalone engine package; rooted or Shizuku-enabled Android 7 devices can automatically apply the compatibility settings required for the Gecko overlay.

---

## Dual Pages (0.6.4)

Dual Pages turns one display into two live web surfaces that remain visible and usable at the same time, instead of treating a large display as one oversized phone page. They sit side by side in landscape and stack vertically in portrait. This is not a tab switcher or a static preview — both System WebViews stay present, and either one can become the active working page with a tap.

**Available for System WebView only** — the option is hidden while the Gecko engine is selected.

### Adjustable Split

The size of the two panes is adjustable rather than locked to a half-screen layout. The default is 5:5, with independent weights from 1 to 9 per pane, so one page can become the primary workspace and the other a narrow companion.

### Two Independent URL Entities

The existing Home Assistant browser URL entity continues to control the left/top page. A second entity, `text.your_device_name_ha_remote_url_right`, controls the right/bottom page.

```yaml
# Left / top page
service: text.set_value
target:
  entity_id: text.your_device_name_ha_remote_url
data:
  value: "http://your-ha-address:8123/lovelace/0"

# Right / bottom page
service: text.set_value
target:
  entity_id: text.your_device_name_ha_remote_url_right
data:
  value: "http://your-ha-address:8123/lovelace/1"
```

Tapping either page gives it focus. URL editing, refresh, cache cleanup, and Web Console actions then apply to the focused page. Console messages carry `[L]` or `[R]` markers so you can tell which page produced them. Settings such as page scale, text size, and User Agent refresh both pages when necessary. Each pane also has its own pull-to-refresh path.

### Use Cases

- **Two Home Assistant dashboards** — a whole-home overview on one side, a room-specific dashboard on the other, each keeping the layout built for its job.
- **Live context beside controls** — a camera, doorbell, solar-production chart, or music interface next to the HA controls that act on it.
- **A shared information display** — a household dashboard or calendar paired with a stock ticker, news feed, transit board, or weather radar. Ava is only hosting the pages, so existing authenticated web tools can be paired without a dedicated integration for each source.

### Setup

1. Go to **Settings** -> **Browser** -> **Page Display** -> **Dual Pages**
2. Ensure the render engine is **System WebView** (Dual Pages is hidden under GeckoView)
3. Adjust the left/right (or top/bottom) weight, 1-9 each
4. Set `text.your_device_name_ha_remote_url` and `text.your_device_name_ha_remote_url_right` to the two pages you want to show

Path: **Ava Settings -> Browser -> Page Display -> Dual Pages**

---

## Features

### Basic Features

| Feature | Description |
|---------|-------------|
| Full Screen | Web page fills entire screen |
| Pull to Refresh | Pull down to refresh page |
| JavaScript | Full JS support |
| Local Storage | LocalStorage supported |
| Page Scale | Initial zoom (0-500, 0=auto) |
| Font Size | Page font size percentage (50-300) |
| Touch / Drag | Toggle touch and drag interaction |

### Advanced Features

| Feature | Description |
|---------|-------------|
| Render Mode | Hardware/software rendering switch |
| Dark Mode Sync | Sync dark mode with Ava and HA dashboard |
| User Agent | Switch browser identity (Android/Desktop/macOS/iOS) |
| Tampermonkey | Userscript support |
| Browser Sidebar | Slide-out menu on the edge |
| Gesture Navigation | Swipe from left edge to go back, swipe left to go forward |
| Browser Commands | Remote control via Home Assistant |
| Sync URL | Sync current browser URL back to HA |
| Clear Cache | Clear browser cache, cookies, and history |
| Scale Slider Entity | Expose a bidirectional scale slider in HA |

---

## Settings

Go to **Settings** -> **Browser**

| Setting | Description | Default |
|---------|-------------|---------|
| Render engine | System WebView or GeckoView | System WebView |
| Pull to Refresh | Allow pull-down to refresh | On |
| Page Scale | Initial zoom (0=auto) | 0 |
| Font Size | Page font size percentage | 100 |
| Touch Enabled | Allow touch interaction | On |
| Drag Enabled | Allow drag operations | On |
| Render Mode | Hardware/software rendering | Hardware |
| Follow Dark Mode | Sync dark mode with app and HA | Off |
| User Agent | Browser identity | Default (Android) |
| Tampermonkey | Enable userscript support | Off |
| Browser Sidebar | Slide-out menu on the edge | On (0.6.2+) |
| Show Web Console in sidebar | Add Web Console shortcut to sidebar | Off |
| Show Clear Cache in sidebar | Add clear cache shortcut to sidebar | Off |
| Show User Agent in sidebar | Add User Agent shortcut to sidebar | Off |
| Show Remote URL in sidebar | Add remote URL editor shortcut to sidebar | Off |
| HTTP Page Boost | Allow plain-HTTP pages to use microphone (requires Voice Channel off) | Off |
| Gesture Navigation | Swipe to navigate back/forward | Off |
| Settings Button | Show gear icon in bottom right | Off |
| Back Key Hide | Press back key to hide browser | On |
| Sync Current URL | Sync browser URL to HA entity | Off |
| Advanced Control | Enable remote browser commands | Off |
| Scale Slider Entity | Expose scale slider in HA | Off |
| Dual Pages | Two independent WebViews with adjustable split (System WebView only) | Off |
| Dual Pages Split | Left/right (or top/bottom) weight, 1-9 each | 5:5 |

### Render Mode

| Mode | Description | Use Case |
|------|-------------|----------|
| Hardware | Uses GPU, better performance | Most devices |
| Software | Uses CPU, better compatibility | Old devices or rendering issues |

### User Agent Options

| Option | Description |
|--------|-------------|
| Default (Android) | Standard Android browser |
| Desktop (Windows) | Pretend to be Windows desktop |
| macOS (Safari) | Pretend to be macOS Safari |
| iOS (iPhone) | Pretend to be iPhone Safari |

---

## Home Assistant Integration

### Recommended Dashboard Setup

Create a dedicated dashboard view for Ava:

```yaml
# configuration.yaml
lovelace:
  mode: yaml
  dashboards:
    ava-dashboard:
      mode: yaml
      filename: ava_dashboard.yaml
      title: Ava
      icon: mdi:tablet
      show_in_sidebar: false
```

### Hide HA Sidebar and Header

Use custom CSS to hide HA sidebar and header:

```css
ha-sidebar { display: none !important; }
.header { display: none !important; }
home-assistant { --app-drawer-width: 0px; }
```

### Open Web Page

```yaml
service: text.set_value
target:
  entity_id: text.your_device_name_ha_remote_url
data:
  value: "http://your-ha-address:8123/lovelace/0"
```

### Close Browser

```yaml
service: text.set_value
target:
  entity_id: text.your_device_name_ha_remote_url
data:
  value: ""
```

### Show/Hide Browser

```yaml
# Show browser
service: switch.turn_on
target:
  entity_id: switch.your_device_name_browser_display

# Hide browser
service: switch.turn_off
target:
  entity_id: switch.your_device_name_browser_display
```

### Advanced Control (Browser Commands)

After enabling Advanced Control, you can remotely control the browser via Home Assistant services.

```yaml
action: esphome.xxx_webview_command
data:
  command: 'your command'
```

| Command | Format | Description |
|---------|--------|-------------|
| Reload page | `{"reload": true}` | Reload current page |
| Clear cache | `{"clearCache": true}` | Clear browser cache |
| Set brightness | `{"brightness": 128}` | Set screen brightness (0-255) |
| Set volume | `{"volume": 50}` | Set volume (0-100) |
| Execute JS | `{"eval": "alert('hello')"}` | Execute JavaScript code |
| Clear injected | `{"eval": ""}` | Clear injected effects |

---

## Advanced Features

### File Upload and Download (both engines)

The overlay browser lives in a service, not an Activity — so Android's normal file picker flow does not work out of the box. Ava bridges this with a transparent trampoline activity:

- **`<input type="file">`** works on both System WebView and GeckoView — tap a file input, the system file picker opens, and the picked file is handed back to the page
- **`<a download>`** and programmatic downloads are intercepted — including `data:` and `blob:` URLs that Android's DownloadListener silently drops (e.g. WebRTC camera snapshot saves)
- On GeckoView (which has no JavascriptInterface), large payloads route through a navigation hook instead

This means HA dashboards with file upload cards, camera snapshot download buttons, and other file-handling web components work the same as in a normal browser.

### Tampermonkey (Userscripts)

Ava includes a lightweight userscript manager based on the [Android-WebMonkey](https://github.com/warren-bank/Android-WebMonkey) project.

**Supported GM APIs:**
- GM_getValue / GM_setValue
- GM_addStyle
- GM_xmlhttpRequest
- GM_cookie
- GM_notification

**Not Supported:**
- GM_download
- GM_webRequest
- unsafeWindow

**How to Use:**
1. Go to **Settings** -> **Browser** -> **Tampermonkey**
2. Enable Tampermonkey
3. Tap **Add Script** to install userscripts
4. Manage installed scripts from the same page

### Browser Sidebar (0.6.2)

Ava's floating browser has a configurable edge sidebar. Shortcuts for the **Browser URL**, **Web Console**, **User Agent**, **userscripts**, and **cache cleanup** can be added as needed, keeping common tools available without leaving the current dashboard.

**Setup:**
1. Go to **Ava Settings → Web Browser → Browser Sidebar**
2. Enable the sidebar
3. Choose position (left or right edge)
4. Toggle the rows you want to appear in the sidebar:
   - **Web Console** — run JavaScript on the current page
   - **Clear Cache** — clear the browser cache
   - **User Agent** — change the browser identity
   - **Remote URL** — edit the remote browser URL

The 0.6.2 release also fixes the sidebar handle disappearing after a strong swipe, duplicate console entries causing crashes, and temporary Home Assistant authentication URLs overwriting the URL entity or exceeding its length limit.

### Web Console (0.6.2)

The **Web Console** runs JavaScript directly on the current page and displays its console output. It is reachable from the browser sidebar when **Show Web Console in sidebar** is enabled.

> **0.6.6:** The Website Console now takes effect immediately on first enable, without needing to force-stop and reopen Ava.

Use it for quick page inspection, one-off automation, or debugging a dashboard without leaving the device.

### HTTP Page Boost (0.6.2)

The optional **HTTP Page Boost** lets plain-HTTP pages use the microphone and other browser capabilities that normally require a secure context.

> Enabling this feature requires **Voice Channel** to be turned off. AvaPro's built-in C++ echo cancellation, native microphone gain, intelligent noise reduction, and other voice-pipeline capabilities are therefore disabled at the same time. This mode is intended for pages that need direct microphone access, SIP calling integrations, or Home Assistant environments where HTTPS is not currently available.

Ava provides those permissions through a local loopback channel while keeping the real page address in the Home Assistant URL entity. The internal `127.0.0.1` address is never written back to Home Assistant.

Path: **Ava Settings → Web Browser → HTTP Boost**

### Using AI to Generate Animation Effects

You can use AI tools to generate custom animation effects (cherry blossoms, snow, stars, etc.) and inject them via the `eval` command.

**Example: Cherry Blossom Animation**

```yaml
service: text.set_value
target:
  entity_id: text.your_device_name_browser_command
data:
  value: '{"eval": "!function(d,b,c,s){d=document,b=d.body,c=d.createElement(\"div\"),s=d.createElement(\"style\"),c.style.cssText=\"position:fixed;top:0;left:0;width:100%;height:100%;z-index:9999;overflow:hidden;pointer-events:none\",s.textContent=\".s{position:absolute;top:-10%;background:linear-gradient(135deg,#fff 20%,#ffb7c5 100%);border-radius:100% 0 120% 0;box-shadow:1px 1px 2px rgba(0,0,0,.1);animation:f linear infinite,w ease-in-out infinite alternate}@keyframes f{0%{opacity:0;transform:translateY(0) rotateX(0) rotateZ(0)}20%{opacity:1}100%{opacity:0;transform:translateY(110vh) rotateX(360deg) rotateZ(720deg)}}@keyframes w{0%{margin-left:-50px}100%{margin-left:50px}}\",d.head.appendChild(s),b.appendChild(c),setInterval(function(p,w,t){p=d.createElement(\"div\"),w=Math.random()*20+8,t=Math.random()*10+6,p.className=\"s\",p.style.cssText=\"left:\"+Math.random()*100+\"%%;width:\"+w+\"px;height:\"+w*1.4+\"px;animation-duration:\"+t+\"s,\"+(Math.random()*4+3)+\"s;animation-delay:-\"+Math.random()*8+\"s\",c.appendChild(p),setTimeout(function(){c.removeChild(p)},t*1e3)},100)}()"}'
```

**Clear Animation Effects**

```yaml
service: text.set_value
target:
  entity_id: text.your_device_name_browser_command
data:
  value: '{"eval": ""}'
```

---

## Large Instance Dashboard Acceleration

On large Home Assistant instances with thousands of entities, the HA frontend subscribes to **every entity** at page load (`get_states` + `subscribe_entities` with no filter). This firehose makes dashboards slow to load and sluggish, especially on low-powered kiosk devices that only need to display a handful of entities.

### HA WebSocket Stripper

[HA WebSocket Stripper](https://github.com/GabrielGoldsteinAnidea/HA-Websocket-Stripper) is an open-source HA add-on that solves this. It is a lightweight reverse proxy that serves your **real** Lovelace dashboards (real frontend, real cards, Mushroom, button-card, everything) but strips the entity WebSocket down to only what each dashboard actually uses.

**How it works:**
- Passes all HTTP traffic straight through to HA (frontend bundles, auth, registries, lovelace config, custom-card resources, untouched)
- Intercepts only `/api/websocket`:
  - Rewrites `subscribe_entities` to include only `entity_ids = <allowlist>`
  - Filters the `get_states` response to the allowlist
- The allowlist is computed from each dashboard's `lovelace/config` (card tree walk + auto-entities expansion + template entity scan), plus your `always_forward` and minus your `never_forward` overrides

**Result:** A kiosk page that previously downloaded thousands of entity states now downloads only a few dozen, with zero visual difference because it is still the real frontend.

### Installation

1. In HA, go to **Settings -> Add-ons -> Add-on Store -> Repositories**, add:
   `https://github.com/GabrielGoldsteinAnidea/HA-Websocket-Stripper`
2. Install **WebSocket Stripper**, open **Configuration**, set your dashboards:
   ```yaml
   dashboards:
     - ava-dashboard
     - home-status
   always_forward: []          # e.g. ["/^sun\\./", "person.you"]
   never_forward: []           # e.g. ["/_battery$/"]
   strip_entities: true
   ```
3. Start the add-on. Browse `http://<ha-host>:8099/ava-dashboard` (port is remappable under the add-on's **Network** tab)
4. Point Ava's browser URL to this proxy address instead of the direct HA URL

### Passwordless Kiosk Login

For wall panels and kiosks, you usually want no password prompt. The add-on supports HA's `trusted_networks` auth provider with two built-in fixes:

1. **`host_network: true`** (built in) so HA sees the real browser IP, not the Docker gateway
2. **`X-Forwarded-For` normalization** (built in) that strips IPv4-mapped IPv6 prefixes

Configure HA's `configuration.yaml`:

```yaml
http:
  use_x_forwarded_for: true
  trusted_proxies:
    - 127.0.0.1
    - ::1

homeassistant:
  auth_providers:
    - type: trusted_networks
      trusted_networks:
        - 192.168.1.0/24      # your kiosk's LAN subnet
      allow_bypass_login: true
    - type: homeassistant      # keep this for password login
```

Then restart HA Core.

### Using with Ava

Once the proxy is running, simply set Ava's browser URL to the proxy address:

```yaml
service: text.set_value
target:
  entity_id: text.your_device_name_ha_remote_url
data:
  value: "http://192.168.1.2:8099/ava-dashboard"
```

Ava's browser will load the dashboard through the proxy, getting the full real frontend but with a trimmed entity subscription. This is especially useful for:
- Old Android 5-7 devices with limited CPU and RAM
- Kiosks displaying a single dashboard with few entities
- Instances with 1000+ entities where dashboard load time exceeds 10 seconds

---

## WebView Health Steward (0.6.5–0.6.8)

WebView Health Steward helps long-running dashboards stay responsive on kiosk devices. It is no longer one master switch — 0.6.8 separates its main behavior into three independent choices.

### Three Independent Controls (0.6.8)

| Control | What it does | Default |
|---------|-------------|--------|
| **Entity-stream scheduling** | Organizes bursts of state changes before handing them to the page. Competes less with a finger while the dashboard is scrolling. Lite batching under pressure/dormancy. | Off |
| **Chunked card rendering** | Leaves off-screen cards out of layout and paint until they approach the viewport, while their data continues to update. Uses `content-visibility`. | Off |
| **Dormant quieting** | Pauses animation and media work behind a hidden browser or screensaver, then resumes it when the dashboard returns. | Off |

Each control can be enabled or disabled independently. Ava does not repeatedly kill or reload the dashboard just to save memory. It first removes work that cannot currently be seen or heard, preserving page state and a continuous return.

The steward runtime still installs with the master switch, but first paint is left alone until a sub-switch is actually on: the entity-stream scroll gate starts disabled (Lovelace layout scroll no longer queues state updates), and Lovelace views are not given CSS `contain`. Chunked-card CSS still injects in a disabled state so existing users who turn that control on keep a safe `content-visibility` + intrinsic-size pair.

Chunked card rendering now arms only under real memory pressure. A healthy split view no longer arms it for the unfocused tile: in a floating overlay the visibility check for that tile can resolve as empty, which parks every card at its estimated height and reads as a frozen pane.

Entity-stream scheduling holds state updates while the dashboard is scrolling, but that hold is now bounded. A page that emits scroll events continuously (virtualized lists, logbook, map cards) can no longer keep the gate shut indefinitely, and a batch that has been waiting too long is delivered even mid-scroll.

Path: **Ava Settings -> Browser -> WebView Health Steward (Beta)**

### Entity Filtering Technology (0.6.8)

Low-memory devices can additionally enable **Entity Filtering Technology**. It retains only the state subscriptions the page appears to need, reducing irrelevant state traffic.

For complex custom cards that may not reveal every entity they use, paste the card editor's opening `type: custom:...` line into **Passthrough card types**. Users maintain a short list of card types instead of dozens or hundreds of individual entity IDs as a dashboard changes.

```
type: custom:...
```

If a card behaves incorrectly with entity filtering enabled, simply disable the feature, or add the card's type to the passthrough list.

### Dashboard Outage Recovery (0.6.8)

An Ava dashboard is often unattended. If the router restarts overnight and Android leaves an error page behind, that page may still be there in the morning.

0.6.8 adds one deliberately narrow recovery rule: **only after a remote dashboard has already failed because of the network** will Ava wait for a validated connection and retry it once.

- A healthy page is never refreshed
- Local and intentionally offline content is left alone
- Certificate or website errors are not mistaken for an outage
- System WebView and Gecko follow the same rule

### Background Memory & Frame Rate (0.6.5–0.6.6)

Additional options for the floating browser (System WebView only; Gecko unchanged):

| Option | What it does |
|--------|-------------|
| **Background Memory Saving** | Purge page cache more aggressively when the browser is hidden/covered or under memory pressure |
| **Reduce Refresh Load** | Cut spare refresh/compositor work on the floating browser (offscreen pre-raster off; best-effort engine features when available) |

### Incremental Rest (0.6.7)

Health Steward now eases the workload in steps rather than all-or-nothing:

- **Entity stream scheduling** groups bursts of state changes before updating the screen
- If a screensaver only covers the page briefly, the dashboard waits where it is; after a long absence or genuine device pressure, animations, video, and other expensive work can rest too
- Revealing the page no longer means reconnecting everything from the beginning each time
- Cards outside the visible part of the screen can wait to be drawn until you scroll to them, while their entity data continues to update
- A complicated custom card no longer makes the whole page abandon optimization simply because every entity cannot be identified

In **dual-page mode**, one dashboard is allowed to settle before the other begins loading, preventing two heavy pages from fighting during a cold start. The side being used stays responsive while the other takes a lighter pace. Even identical left and right addresses keep the two-pane layout the user selected.

The occasional `ERR_UNSAFE_PORT` on the right pane after repeated refreshes is also fixed. Internal light and dark changes are no longer mistaken for websites, and clearing cache, cookies, or history from the sidebar now refreshes both active panes together.

### Web Screensaver as a Resident Page (0.6.5)

Web screensavers now make sense as long-running idle pages on a wall display. Leaving the screensaver lets the page rest quietly; returning restores the same content and catches up Home Assistant states received while it was hidden. Normal wake and idle cycles no longer mean repeatedly cold-loading the page.

Ava continues watching the screensaver while it is visible. It can recover from failed loads, temporary network loss, and an exited page. The page is fully released only when the screensaver is disabled, Ava exits, or its service ends.

### HA Kiosk Sidebar Toggle (0.6.5)

Home Assistant can now switch directly between **Kiosk Collapse** and **Kiosk Expand** from Ava's sidebar. The change is immediate: it does not reload the page, step backward through history, or break pull-to-refresh.

Dual Pages also use empty space intelligently: clearing one address lets the remaining page fill the display; clearing both closes the browser instead of leaving an empty split.

Path: **Ava Settings -> Browser -> Browser Sidebar -> HA Kiosk Mode**

---

## Graded WebView Performance Scheduling (0.7.3)

WebView Health Steward (0.6.5–0.6.8) focused on keeping dashboards alive. 0.7.3 takes the next step: **graded performance scheduling** with three overall performance tiers, each layer independently tunable.

### Performance Tiers

The same tablet is a video intercom by day, a bedside card overnight, and a full dashboard on weekends. 0.7.3 lets the browser pick one overall pace, then fine-tune layer by layer.

| Tier | Behavior | Best For |
|------|----------|----------|
| **High performance** | Cameras and live pages update continuously, every frame delivered | Video intercom, live monitoring |
| **Adaptive** (default) | Full speed while you are looking, easing off once you walk away | Everyday HA dashboards |
| **Power saver** | Enters rest sooner, pauses drawing until a touch restores it | Bedside cards, door screens, text-only status |

All three tiers can be switched directly from Home Assistant — `browser_power_mode` is a **select entity**. Pick and it takes effect immediately, no Ava restart. One `select_option` in an automation swaps the gear on a schedule.

```yaml
# Auto-switch to power saver at night
service: select.select_option
target:
  entity_id: select.your_device_name_browser_power_mode
data:
  option: Power saver
```

Path: **Settings → Display & Browser → Browser Settings → Browser performance policy**

### Layered Scheduling

Within each tier, the scheduler is aware of what the device is doing as a whole, not just what the browser is doing:

| State | Scheduling Behavior |
|-------|---------------------|
| Dashboard visible, user interacting | Full performance — no throttling, all cards render normally |
| Dashboard visible, idle | Light scheduling — entity updates batched, off-screen cards deferred |
| Dashboard hidden behind another app | Dormant quieting — animations and media paused |
| Screensaver active | Deep idle — entity stream paused, only essential state tracked |
| Voice session active | Voice gets priority — browser work deferred until the session ends |

A voice command, an incoming call, or a timer alarm can temporarily deprioritize the browser so the voice path gets the CPU it needs — then the browser resumes smoothly when the voice session ends.

**Entity interest tracking:** When Live State (see [HA Direct Connection](HA-Direct-Connection)) is enabled, the browser tells the state subscription which entities are currently visible on the displayed page. Navigating to a different dashboard page updates the interest set — only entities on the current page are streamed, reducing WebSocket traffic and rendering work for off-screen cards.

---

## System WebView is the default path (0.7.4)

Running today’s HA frontend on a 2018 tablet, heavy custom cards used to render wrong. For years the answer was “install the Gecko engine pack”: a second process, a second memory footprint, two OTAs.

The compatibility layer now lives in the **system WebView**:

- Syntax is lowered on the fly so old engines parse today’s JavaScript
- Missing APIs are polyfilled
- Camera cards stop flashing white
- 32-bit memory exhaustion self-heals instead of crash-looping
- Only syntax is intercepted; on failure, original bytes are returned; card logic is never modified
- The layer reaches down to **Chromium 69**

The Gecko pack can be uninstalled and kept as an escape pod. The same compatibility layer is in the Gecko pack too.

**0.7.4 also:** sidebar page zoom (bidirectional with the HA scale entity); new installs turn sidebar tools on by default (Tampermonkey stays off); Web console input can expand fullscreen.

**0.7.6:** Meta Portal reported Chrome 131 as Chrome 14 and the legacy transpiler wrecked Lovelace ([#217](https://github.com/knoop7/Ava-Pro/issues/217)). Ava now reads the User-Agent; the transpiler can be turned off in browser settings. Picking Gecko on older devices has a host recovery ladder for Android 5–16 ([#216](https://github.com/knoop7/Ava-Pro/issues/216)).

**0.7.7:** opening Browser Display no longer crashes on Android 5.1.1 ([#219](https://github.com/knoop7/Ava-Pro/issues/219)).

If the Gecko child process will not show the dashboard, punch it from ADB — see [ADB Commands](ADB-Commands#show-browser-manual-handoff-test).

Path: **Ava Settings → Display & Browser → Browser settings**

### Sidebar zoom and the web console (0.7.4)

The browser sidebar has a page-zoom control: tap to expand the slider in place. It stays in step with the Home Assistant scale entity, and collapses when idle. New installs turn sidebar tools on by default. Tampermonkey stays off until you enable it.

The web console input has an expand control so a long script can be written fullscreen before send.

### When Health Steward is off (0.7.4)

Turning Browser Health Steward off does not leave a heavy dashboard to crash in a loop. If the page is using too much memory, Ava still refreshes it at a quiet moment.

**0.7.6:** dashboards with many entities get a tighter subscription — only what the current page needs. Pressure and frame rate are visible on the health page.

### Shade, sidebar, and reload (0.7.6–0.7.7)

The browser’s row in the notification shade, the sidebar, and the display switch in Home Assistant are the **same** visibility: hidden means hidden. **Exit** closes it. **Reload** tears the page down and brings it back, so it does not stay stuck halfway.

Pull to refresh lives inside the page, inset the same way as the direction keys.

If Back is covered, use [Overlay escape](Floating-Windows#overlay-escape-notification).

---

## FAQ

### Web page shows blank?

1. Check if URL is correct
2. Check network connection
3. Try switching render mode (hardware/software)
4. Try switching to GeckoView engine
5. Check if HA is accessible

### Web page loads slowly?

1. Check network speed
2. Simplify dashboard content
3. Reduce animation effects
4. Try GeckoView engine on old devices
5. If you have a large HA instance (thousands of entities), see [Large Instance Dashboard Acceleration](#large-instance-dashboard-acceleration) above

### Touch not responding?

1. Check if Touch Enabled is on
2. Check overlay permission
3. Try restarting service
4. Check if other overlays are blocking

### Keyboard doesn't work in browser?

1. This may be a WebView issue on certain devices
2. Try switching to GeckoView engine
3. Check if the system WebView is up to date

### Browser doesn't follow dark mode?

1. Enable **Follow Dark Mode** in Settings -> Browser
2. Check if Ava dark mode is enabled
3. Check if HA dashboard supports dark mode

### GeckoView engine install failed?

1. Check device architecture (arm64-v8a or armeabi-v7a required)
2. Check network connection
3. Ensure overlay permission is granted for the engine pack
4. Try again later if download fails
5. If the ROM rewrites the pack and the file check fails, Ava confirms the install by version instead of refusing (0.7.4)

---

*Back to [Home](Home)*
