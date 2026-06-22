# Sensors

Ava can read device sensor data and expose it to Home Assistant, including environment sensors, battery, proximity, and diagnostic information.

---

## Sensor Categories

| Category | Description |
|----------|-------------|
| Environment Sensors | Light, magnetic field, ambient noise |
| Battery Monitor | Battery level, voltage, charging status |
| Proximity Sensor | Object proximity detection |
| Diagnostic Sensors | WiFi, IP, storage, memory, uptime |

---

## Environment Sensors

Go to **Settings** -> **Device Controls** -> **Environment Sensors**

| Sensor | Description | Unit | HA Entity |
|--------|-------------|------|-----------|
| Light Sensor | Ambient light intensity | lux | `sensor.your_device_name_light_level` |
| Magnetic Sensor | Magnetic field strength | μT | `sensor.your_device_name_magnetic_field` |
| Ambient Noise | Estimated noise level from microphone PCM | - | `sensor.your_device_name_ambient_noise` |

### Settings

| Setting | Description |
|---------|-------------|
| Environment Sensors | Enable reading available sensors |
| Update Interval | How often to publish sensor data to HA |

### Light Sensor

Measures ambient light intensity. Used for:
- Light sensor screen off feature
- Real-time data updates to HA

**Use case - Auto-adjust lighting:**
```yaml
automation:
  - alias: "Auto Light Adjustment"
    trigger:
      - platform: numeric_state
        entity_id: sensor.ava_light_level
        below: 50
    action:
      - service: light.turn_on
        target:
          entity_id: light.living_room
```

### Magnetic Sensor

Measures ambient magnetic field strength. Calculates combined value from three axes:
```
magnitude = sqrt(x² + y² + z²)
```

Can be used to detect metal objects or door/window open/close.

### Ambient Noise

Estimates ambient noise level from microphone PCM data and exposes it as a diagnostic sensor. Useful for monitoring environment noise levels.

---

## Battery Monitor

Go to **Settings** -> **Device Controls** -> **Battery Monitor**

| Sensor | Description | HA Entity |
|--------|-------------|-----------|
| Battery Level | Battery percentage | `sensor.your_device_name_battery_level` |
| Battery Voltage | Battery voltage | `sensor.your_device_name_battery_voltage` |
| Charging Status | Charging or discharging | `sensor.your_device_name_charging_status` |

---

## Proximity Sensor

Go to **Settings** -> **Device Controls** -> **Proximity Sensor**

| Sensor | Description | HA Entity |
|--------|-------------|-----------|
| Proximity | Object proximity detection | `binary_sensor.your_device_name_proximity` |
| Proximity Distance | Distance value | `sensor.your_device_name_proximity_distance` |

### Settings

| Setting | Description |
|---------|-------------|
| Proximity Sensor | Enable proximity sensor |
| Send to Home Assistant | Expose proximity distance as HA sensor |
| Proximity Wake | Wake screen when object is near |
| Trigger Threshold | Wake screen when closer than this |
| Away Delay | Seconds before marking as away |
| Send Interval | How often to send proximity distance to HA |

**Use case - Wake screen when someone approaches:**
```yaml
automation:
  - alias: "Proximity Wake"
    trigger:
      - platform: state
        entity_id: binary_sensor.ava_proximity
        to: "on"
    action:
      - service: switch.turn_off
        target:
          entity_id: switch.ava_screensaver
```

---

## Diagnostic Sensors

Go to **Settings** -> **Device Controls** -> **Diagnostic Sensors**

| Sensor | Description | HA Entity |
|--------|-------------|-----------|
| WiFi Signal | WiFi signal strength | `sensor.your_device_name_wifi_signal` |
| Device IP | Network address | `sensor.your_device_name_device_ip` |
| Storage | Remaining storage capacity | `sensor.your_device_name_storage_free` |
| Memory | Used memory | `sensor.your_device_name_memory_usage` |
| Uptime | Device running time | `sensor.your_device_name_device_uptime` |
| Microphone Volume | Microphone volume level | `sensor.your_device_name_microphone_volume` |

### System Control Entities

| Entity | Description |
|--------|-------------|
| `button.your_device_name_kill_app` | Force close Ava app |
| `button.your_device_name_reboot_device` | Reboot the entire device (requires root) |

---

## Intent Launcher

Go to **Settings** -> **Device Controls** -> **Android Intent Executor**

Remote intent execution via Home Assistant. See [Intent Launcher](Intent-Launcher.md) for detailed guide.

---

## Device Capability Detection

Ava automatically detects if device has these sensors:

| Detection | Description |
|-----------|-------------|
| hasLightSensor | Has light sensor |
| hasMagneticSensor | Has magnetic sensor |
| hasProximitySensor | Has proximity sensor |
| hasAnySensor | Has any sensor |

If device lacks a sensor, the corresponding entity will not be created.

---

## FAQ

### Sensor data not updating?

1. Check if device has that sensor
2. Check if Ava service is running
3. Check the update interval setting
4. Some device sensors may be restricted by system

### Light sensor screen off not working?

1. Confirm device has light sensor
2. Check if "Turn off in dark" is enabled in Screensaver settings
3. Make sure sensor isn't blocked

### Proximity sensor wake not working?

1. Confirm device has proximity sensor
2. Check if Proximity Wake is enabled
3. Check proximity sensor's maximum range
4. Adjust trigger threshold

### Battery sensor not showing?

1. Enable Battery Monitor in Settings -> Device Controls
2. Check if device reports battery info

### Reboot device not working?

1. Reboot requires root access
2. Check root status in Settings -> Permissions
3. Alternatively, use Shizuku for elevated permissions

---

*Back to [Home](Home.md)*
