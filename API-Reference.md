# SindenPS Web Dashboard API Reference

### This document describes the HTTP APIs exposed by the Flask backend (`app.py`) and consumed by the SindenPS Dashboard frontend (`index.html`). The dashboard provides local management of lightgun services, configuration, profiles, backups, firmware, updates and system operations.
---

## Overview

- Backend: Python 3 + Flask
- Frontend: Single-page HTML/CSS/JavaScript dashboard
- Transport: JSON over HTTP
- Authentication: None
- Intended Environment: Trusted local network only
- Base URL: `http://<host>`

All API endpoints are prefixed with `/api/` unless otherwise stated. 【1-13e199】【2-c5c851】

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
  "sindenps_version": "1.2.3"
}
```

---

# Temperature API

## GET /api/temperature

Returns the Raspberry Pi CPU temperature.

### Response

```json
{
  "ok": true,
  "temperature": 47.3,
  "state": "Normal"
}
```

Possible states:

- Normal
- Warm
- Hot

【2-c5c851】【3-42b92a】

---

# Service Management APIs

## GET /api/services

Returns the status of managed systemd services.

### Response

```json
{
  "lightgun.service": "active",
  "lightgun-monitor.service": "inactive"
}
```
---

## POST /api/service/<service>/<action>

Start, stop or restart a managed service.

### Supported Services

- `lightgun.service`
- `lightgun-monitor.service`

### Supported Actions

- `start`
- `stop`
- `restart`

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

Returns the detected operating mode and adapter information.

### Response

```json
{
  "ok": true,
  "platform": "ps1",
  "detecting": false,
  "adapters": [
    {
      "player": 1,
      "vendor": "GCON45",
      "variant": "PAL",
      "firmware": "PAL"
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
| detecting | adapter detection active |
| adapters | detected adapters |
| vendor | adapter vendor |
| variant | PAL / NTSC / ANALOG / DHT |
| firmware | detected adapter firmware |

---

# Adapter APIs

## GET /api/adapters

Returns detected adapter information.

### Response

```json
{
  "ok": true,
  "adapters": [
    {
      "player": 1,
      "alias": "/dev/ttyGCON45S_0",
      "target": "/dev/ttyUSB0",
      "firmware": "PAL"
    }
  ]
}
```

### Notes

- Multiple adapters may be returned.
- Both Player 1 and Player 2 adapters are supported.
- Used by the Connected Adapters dashboard panel.

---

# System Power Actions

## POST /api/system/<action>

Performs power management operations.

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

# Sinden Log

## GET /api/sinden-log

Returns the current Sinden runtime log.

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
  "source": "live",
  "profile": ""
}
```
---

## POST /api/config/save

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
  "path": "/config/file",
  "backup": "/config/backups/file.TIMESTAMP.bak"
}
```
---

# Profile Management

## GET /api/config/profiles?platform=<ps1|ps2>

Returns available profiles.

### Response

```json
{
  "ok": true,
  "profiles": [
    {
      "name": "default",
      "path": "/path/profile.config",
      "mtime": 1700000000
    }
  ]
}
```
---

## POST /api/config/profile/save

### Request

```json
{
  "platform": "ps2",
  "name": "myprofile",
  "overwrite": false
}
```

### Response

```json
{
  "ok": true,
  "profile": "myprofile"
}
```
---

## POST /api/config/profile/load

Loads a profile into the live configuration.

### Response

```json
{
  "ok": true,
  "backup": "/config/backups/file.TIMESTAMP.bak"
}
```
---

## POST /api/config/profile/delete

Deletes a saved profile.

### Response

```json
{
  "ok": true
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
      "mtime": 1700000000,
      "size": 12345
    }
  ]
}
```
---

## POST /api/config/backup/restore

### Request

```json
{
  "platform": "ps2",
  "filename": "backupfile.bak"
}
```

### Response

```json
{
  "ok": true,
  "backup": "/config/backups/file.TIMESTAMP.bak"
}
```
---

# Driver Update APIs

## GET /api/update/status

Returns current driver update state.

---

## GET /api/update/check?channel=<channel>

### Supported Channels

- latest
- previous
- beta
- ubuntu

---

## POST /api/update/apply

### Request

```json
{
  "channel": "latest"
}
```
---

## GET /api/update/logs

Returns driver update logs.

### Response

```json
{
  "logs": "<update log>"
}
```
---

# SindenPS Platform Update APIs

## GET /api/sindenps/status

### Response

```json
{
  "ok": true,
  "running": false
}
```
---

## POST /api/sindenps/update

### Success

```json
{
  "ok": true
}
```

### Error

```json
{
  "ok": false,
  "error": "Update already running"
}
```
---

## GET /api/sindenps/logs

### Response

```json
{
  "logs": "<platform update log>"
}
```

【1-13e199】【2-c5c851】

---

# Dashboard Icon APIs

## GET /api/iconset

Returns active dashboard icon set.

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
---

## GET /api/firmware/logs

### Response

```json
{
  "logs": "<firmware log>"
}
```
---

## GET /api/firmware/list

### Response

```json
{
  "ok": true,
  "files": [
    "firmware.hex"
  ]
}
```
---

## GET /api/firmware/ports

### Response

```json
{
  "ok": true,
  "ports": [
    "/dev/ttyGCON45S_0",
    "/dev/ttyGCON45S_1"
  ]
}
```
---

## POST /api/firmware/flash

### Request

```json
{
  "filename": "firmware.hex",
  "port": "/dev/ttyGCON45S_0",
  "baud": "57600"
}
```

### Supported Baud Rates

- 57600
- 115200

### Validation

- Only `.hex` files accepted
- `.with_bootloader.` images rejected
- Single flash operation at a time

### Errors

- 400 Invalid firmware
- 404 Firmware not found
- 409 Busy

---

# Progressive Web App Assets

## GET /manifest.json

Returns dashboard web-app manifest.

## GET /apple-touch-icon.png

Returns Apple home-screen icon.

---

# Static Assets

- /logo.png
- /ps1.png
- /ps1-u.png
- /ps2.png
- /ps2-u.png
- /hb.png
- /hb-u.png
- /sony.png
- /pal.png
- /ntsc.png
- /analog.png
- /dht.png
- /load.png
- /offline.png
- /favicon.ico
- /apple-touch-icon.png
- /manifest.json

---

# Frontend Integration Notes

The dashboard uses fetch() and live polling.

| Function | Interval |
|-----------|-----------|
| Service Status | 1 second |
| Service Logs | 1 second |
| Lightgun Log | 1 second |
| Platform Detection | 2 seconds |
| Adapter Detection | 5 seconds |
| Temperature | 5 seconds |
| Firmware Status | 5 seconds |
| Platform Update Status | 5 seconds |
| Driver Update Status | 5 seconds |

Features include:

- Automatic platform detection
- Dynamic theme switching
- Dual adapter support
- Live log streaming
- Live firmware logs
- Live update logs
- Profile management
- Backup management
- Mobile pull-to-refresh support

---

# Security Notes

The dashboard can perform privileged actions including:

- systemctl operations
- configuration file modification
- firmware flashing
- software updates
- system reboot and shutdown

This software is intended for trusted local network environments only.

Do not expose the dashboard directly to the Internet.

