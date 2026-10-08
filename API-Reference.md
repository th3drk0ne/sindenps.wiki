# SindenPS Web Dashboard API Reference

This document describes the HTTP APIs exposed by the Flask backend (`app.py`) and consumed by the SindenPS Dashboard frontend (`index.html`).

The dashboard provides local management of:

- Lightgun services
- Adapter detection
- Configuration management
- Profiles
- Backups and restores
- Firmware flashing
- Compatibility guides
- Fan controller management
- Platform updates
- System management

---

# Overview

- Backend: Python 3 + Flask
- Frontend: Single-page HTML/CSS/JavaScript dashboard
- Transport: JSON over HTTP
- Authentication: None
- Intended Environment: Trusted local network only
- Base URL:

```text
http://<host>
```

All API endpoints are prefixed with `/api/` unless otherwise stated.

---

# Health & Status

## GET /healthz

Simple service health check.

### Response

```json
{
  "ok": true
}
```

---

# Version API

## GET /api/version

Returns the installed SindenPS platform version.

### Response

```json
{
  "ok": true,
  "sindenps_version": "1.0.18"
}
```

---

# Temperature API

## GET /api/temperature

Returns Raspberry Pi CPU temperature information.

### Response

```json
{
  "ok": true,
  "temperature": 47.3,
  "state": "NORMAL"
}
```

### Possible States

- NORMAL
- WARM
- HOT

---

# Service Management APIs

## GET /api/services

Returns current service status.

### Response

```json
{
  "lightgun.service": "active",
  "lightgun-monitor.service": "active"
}
```

---

## POST /api/service/<service>/<action>

Controls a service.

### Supported Services

- lightgun.service
- lightgun-monitor.service
- fan-controller.service

### Supported Actions

- start
- stop
- restart

### Response

```json
{
  "success": true,
  "status": "active"
}
```

---

## GET /api/logs/<service>

Returns `systemctl status` output for a service.

### Response

```json
{
  "logs": "<systemd output>"
}
```

---

# Platform Detection

## GET /api/platform

Returns active operating mode and connected adapter information.

### Response

```json
{
  "ok": true,
  "platform": "ps1",
  "firmware": "KONAMI-PAL",
  "vendor": "KONAMI",
  "variant": "PAL",
  "detecting": false,
  "fan_supported": true,
  "pi_model": "Pi4",
  "adapters": [
    {
      "firmware": "KONAMI-PAL",
      "vendor": "KONAMI",
      "variant": "PAL"
    }
  ]
}
```

### Detection In Progress

```json
{
  "ok": true,
  "detecting": true
}
```

### Fields

| Field | Description |
|---------|---------|
| platform | ps1 or ps2 |
| firmware | Full detected firmware string |
| vendor | Adapter vendor |
| variant | PAL / NTSC / ANALOG / DHT |
| detecting | Adapter detection currently running |
| fan_supported | PWM fan support available |
| pi_model | Raspberry Pi model |
| adapters | Connected adapters |

---

# Adapter APIs

## GET /api/adapters

Returns connected adapter details.

### PS1 Response

```json
{
  "ok": true,
  "adapters": [
    {
      "player": 1,
      "alias": "/dev/ttyGCON45S_0",
      "target": "/dev/ttyUSB0",
      "firmware": "KONAMI-PAL",
      "serial_type": "CH340",
      "expected_baud": "57600"
    }
  ]
}
```

### PS2 Response

```json
{
  "ok": true,
  "adapters": [
    {
      "player": 1,
      "alias": "/dev/ttyGCON2S_0",
      "target": "/dev/ttyAMA0",
      "firmware": ""
    }
  ]
}
```

### Fields

| Field | Description |
|---------|---------|
| player | Player number |
| alias | Friendly adapter alias |
| target | Actual serial device |
| firmware | Detected firmware |
| serial_type | USB serial chipset |
| expected_baud | Detected flashing baud rate |

---

# Fan Controller APIs

## GET /api/fan/status

Returns fan controller installation and runtime status.

### Response

```json
{
  "installed": true,
  "status": "active"
}
```

### Possible Status Values

- active
- inactive
- failed
- not-installed

---

## POST /api/fan/install

Installs PWM fan controller support.

### Response

```json
{
  "ok": true,
  "output": "...",
  "error": ""
}
```

---

## GET /api/fan/config

Returns current fan curve configuration.

### Response

```json
{
  "ok": true,
  "config": {
    "tempSteps": [63, 65, 70, 75, 80, 85],
    "speedSteps": [65, 70, 75, 80, 90, 100],
    "minSpin": 63,
    "hystDrop": 5
  },
  "path": "/opt/fan-controller/fan_curve.json"
}
```

---

## POST /api/fan/config

Updates fan configuration and restarts the service.

### Request

```json
{
  "tempSteps": [63, 65, 70],
  "speedSteps": [65, 75, 90],
  "minSpin": 63,
  "hystDrop": 5
}
```

### Response

```json
{
  "ok": true,
  "config": {},
  "backup": "/opt/fan-controller/fan_curve.json.bak",
  "restarted": true,
  "status": "active"
}
```

---

# System Power APIs

## POST /api/system/<action>

Performs operating system power management.

### Supported Actions

- reboot
- shutdown

### Response

```json
{
  "ok": true
}
```

---

# Sinden Runtime Log

## GET /api/sinden-log

Returns the active Sinden runtime log.

### Response

```json
{
  "logs": "<log contents>"
}
```

---

# Configuration APIs

## GET /api/config?platform=<ps1|ps2>&profile=<name>

Returns configuration settings.

### Response

```json
{
  "ok": true,
  "platform": "ps2",
  "path": "/path/to/config",
  "player1": [],
  "player2": [],
  "player1Groups": [],
  "player2Groups": [],
  "player2_supported": true,
  "source": "live",
  "profile": ""
}
```

### Additional Fields

| Field | Description |
|---------|---------|
| player1Groups | Categorised Player 1 settings |
| player2Groups | Categorised Player 2 settings |
| player2_supported | Player 2 support on current hardware |
| source | live or profile |

---

## POST /api/config/save

Saves configuration changes.

### Request

```json
{
  "platform": "ps2",
  "player1": [],
  "player2": []
}
```

### Response

```json
{
  "ok": true,
  "platform": "ps2",
  "path": "/home/sinden/Lightgun/PS2/LightgunMono.exe.config",
  "backup": "/config/backups/file.TIMESTAMP.bak"
}
```

---

# Profile Management

## GET /api/config/profiles?platform=<ps1|ps2>

Lists saved profiles.

### Response

```json
{
  "ok": true,
  "platform": "ps2",
  "profiles": [
    {
      "name": "Default",
      "path": "/path/profile.config",
      "mtime": 1700000000
    }
  ]
}
```

---

## POST /api/config/profile/save

Creates a profile from the current configuration.

### Request

```json
{
  "platform": "ps2",
  "name": "MyProfile",
  "overwrite": false
}
```

### Response

```json
{
  "ok": true,
  "platform": "ps2",
  "profile": "MyProfile",
  "path": "/path/profile.config"
}
```

---

## POST /api/config/profile/load

Loads a saved profile.

### Request

```json
{
  "platform": "ps2",
  "name": "MyProfile"
}
```

### Response

```json
{
  "ok": true,
  "platform": "ps2",
  "profile": "MyProfile",
  "path": "/path/live.config",
  "backup": "/path/backup.bak"
}
```

---

## POST /api/config/profile/delete

Deletes a profile.

### Request

```json
{
  "platform": "ps2",
  "name": "MyProfile"
}
```

### Response

```json
{
  "ok": true,
  "platform": "ps2",
  "profile": "MyProfile"
}
```

---

# Last Active Profile

## GET /api/settings/profile?platform=<ps1|ps2>

Returns the last activated profile.

### Response

```json
{
  "ok": true,
  "profile": "Default"
}
```

---

# Backup & Restore

## GET /api/config/backups?platform=<ps1|ps2>

Returns available backups.

### Response

```json
{
  "ok": true,
  "platform": "ps2",
  "backups": [
    {
      "name": "LightgunMono.exe.config.TIMESTAMP.bak",
      "path": "/path/file.bak",
      "mtime": 1700000000,
      "size": 12345
    }
  ]
}
```

---

## POST /api/config/backup/restore

Restores a backup.

### Request

```json
{
  "platform": "ps2",
  "filename": "LightgunMono.exe.config.TIMESTAMP.bak"
}
```

### Response

```json
{
  "ok": true,
  "platform": "ps2",
  "path": "/path/live.config",
  "restored_from": "/path/backup.bak",
  "safety_backup": "/path/restore.bak"
}
```

---

# Game Compatibility Guide API

## GET /api/game-guides

Returns PS1 and PS2 lightgun compatibility guide data.

### Response

```json
{
  "ok": true,
  "games": [
    {
      "title": "Time Crisis",
      "system": "PS1",
      "players": 1,
      "gun_support": [],
      "ports": [],
      "requirements": [],
      "notes": []
    }
  ]
}
```

### Notes

- Supports PS1 and PS2 entries.
- Used by the Compatibility Guide modal.
- Includes gun support information.
- Includes port mapping requirements.
- Includes game-specific notes and requirements.

---

# Dashboard Icon APIs

## GET /api/iconset

Returns current dashboard icon style.

### Response

```json
{
  "ok": true,
  "iconset": "pal"
}
```

### Values

- pal
- us

---

## POST /api/iconset

### Request

```json
{
  "iconset": "us"
}
```

### Response

```json
{
  "ok": true
}
```

---

# Firmware APIs

## GET /api/firmware/status

Returns current firmware flashing status.

### Response

```json
{
  "ok": true,
  "state": "idle",
  "message": "",
  "port": "",
  "file": "",
  "baud": "57600",
  "last_result": ""
}
```

### Possible States

- idle
- flashing
- complete
- error

---

## GET /api/firmware/logs

### Response

```json
{
  "logs": "<firmware logs>"
}
```

---

## GET /api/firmware/list

Returns available firmware files.

### Response

```json
{
  "ok": true,
  "files": [
    "KONAMI.HEX",
    "GCON45.HEX"
  ]
}
```

---

## GET /api/firmware/ports

Returns available adapter ports suitable for flashing.

### Response

```json
{
  "ok": true,
  "ports": [
    {
      "port": "/dev/ttyGCON45S_0",
      "device": "CH340",
      "expected_baud": "57600"
    }
  ]
}
```

### Device Types

- CH340
- FTDI
- CP2102
- ATmega16U2
- Unknown

---

## POST /api/firmware/flash

Flashes firmware to a connected adapter.

### Request

```json
{
  "filename": "KONAMI.HEX",
  "port": "/dev/ttyGCON45S_0"
}
```

### Validation

- Only `.hex` firmware files allowed
- `.with_bootloader.` files rejected
- One flash operation at a time

### Errors

| Code | Description |
|--------|--------|
| 400 | Invalid firmware |
| 404 | Firmware not found |
| 409 | Flash already running |
| 500 | Flash failed |

---

# SindenPS Platform Updates

## GET /api/sindenps/status

Returns update state.

### Response

```json
{
  "ok": true,
  "running": false
}
```

---

## POST /api/sindenps/update

Starts a platform update.

### Response

```json
{
  "ok": true
}
```

### Busy Response

```json
{
  "ok": false,
  "error": "Update already running"
}
```

---

## GET /api/sindenps/logs

Returns update logs.

### Response

```json
{
  "logs": "<platform update log>"
}
```

---

# Progressive Web App Assets

## GET /manifest.json

Returns web app manifest.

## GET /apple-touch-icon.png

Returns Apple home-screen icon.

---

# Static Assets

```text
/logo.png

/ps1.png
/ps1-u.png

/ps2.png
/ps2-u.png

/hb.png
/hb-u.png

/sony.png

/philips.png
/philips-u.png

/pal.png
/ntsc.png
/analog.png
/dht.png

/load.png
/offline.png

/favicon.ico
/apple-touch-icon.png
/manifest.json
```

---

# Frontend Integration Notes

The dashboard relies heavily on fetch() polling.

| Function | Interval |
|-----------|-----------|
| Service Status | 1 second |
| Service Logs | 1 second |
| Lightgun Runtime Log | 1 second |
| Platform Detection | 2 seconds |
| Mode Indicator Refresh | 2 seconds |
| Firmware Port Refresh | 3 seconds |
| Adapter Detection | 5 seconds |
| Temperature Refresh | 5 seconds |
| Firmware Status | 5 seconds |
| Firmware Logs | 5 seconds |
| Platform Update Status | 5 seconds |
| Platform Update Logs | 5 seconds |

---

# Dashboard Features

- Automatic platform detection
- Automatic adapter detection
- Dynamic vendor themes
- Philips CD-i support
- Hyper Blaster support
- Sony Gun support
- Dual adapter support
- Live service logs
- Live runtime logs
- Firmware flashing
- Firmware log streaming
- Platform updates
- Profile management
- Backup management
- Game compatibility guide
- Fan curve editor
- Fan service installation
- Mobile pull-to-refresh support
- Progressive Web App support

---

# Security Notes

The dashboard can perform privileged operations including:

- systemctl service control
- lightgun service restart
- firmware flashing
- configuration editing
- profile activation
- profile deletion
- backup restoration
- platform updates
- fan controller installation
- fan controller configuration
- system reboot
- system shutdown

This software is intended for trusted local network environments only.

⚠️ Do not expose the dashboard directly to the Internet.