# SindenPS Dashboard

## Quick Start (New Users)

This section gets you up and running with the SindenPS Web Dashboard in just a few minutes.

---

## 1. Power On & Wait

- Power on your Raspberry Pi running SindenPS
- Allow **1-2 minutes** for services to start
- Adapter detection and platform identification occur automatically

---

## 2. Open the Dashboard

From a phone, tablet or PC on the same network, open:

```text
http://sindenps.local
```

Depending on your network configuration, you may need to use:

```text
http://sindenps.home
```

or

```text
http://sindenps.home.arpa
```

If mDNS resolution is unavailable, use the IP address of your SindenPS device.

This behaviour is dependent on how your router handles mDNS forwarding.

---

## 3. Check Dashboard Status

At the top of the page you'll see:

- SindenPS logo
- Current platform indicator
- Region indicator (PAL / NTSC / ANALOG / DHT)
- Dual adapter indicators when two adapters are connected
- Real-time adapter status
- Automatic vendor theme selection

### Status Indicators

| Indicator | Meaning |
|------------|------------|
| G-Con45 | PlayStation 1 Namco mode |
| Hyper Blaster | Konami mode |
| Sony | Sony analog mode |
| Philips | Philips CD-i mode |
| G-Con2 | PlayStation 2 mode |
| Loading | Adapter detection/configuration in progress |
| Offline | `lightgun.service` is not running |

If the dashboard shows **Offline**:

1. Open **Service Menu**
2. Start `lightgun.service`
3. Wait a few seconds for detection to complete

### Automatic Theme Colours

- Red = Namco G-Con45 / Guncon
- Blue = Namco G-Con2 / Guncon2
- Yellow = Konami Hyper Blaster / Justifier
- Green = Sony Analog
- Purple = Philips CD-i

---

## 4. Start the Lightgun Service

1. Open **Service Menu**
2. Locate `lightgun.service`
3. Click **Start**
4. Wait until status changes to:

```text
active
```

Optional:

```text
lightgun-monitor.service
```

can also be started.

---

## 5. Verify Platform Detection

The platform is detected automatically.

The active mode is shown by:

- Dashboard icons
- Dashboard colour theme
- Platform indicators
- Connected Adapter information

No manual platform selection is required.

---

## 6. Verify Adapter Detection

Open **Service Menu** and review the **Connected Adapters** section.

The dashboard automatically displays:

- Connected adapters
- Player numbers
- Firmware type
- Serial chipset
- Upload baud rate

Example:

```text
Player 1
Alias       : /dev/ttyGCON45S_0
Device      : /dev/ttyUSB0
Serial Type : CH340
Baud        : 57600
Firmware    : KONAMI-PAL
```

If adapters are still being configured:

```text
Configuring Adapters...
```

will be displayed.

---

## 7. Edit Configuration

1. Open **Configuration**
2. Player 1 and Player 2 are shown separately
3. Settings are grouped by category
4. Original configuration comments are displayed below settings

Categories include:

- Device & Ports
- Calibration
- Camera & Exposure
- Recoil
- Buttons
- Joystick Mode

When finished:

1. Click **Save & Restart**

The dashboard automatically:

- Creates a backup
- Saves the configuration
- Restarts `lightgun.service`

---

## 8. Use Profiles (Recommended)

Profiles allow rapid switching between configurations.

### Save a Profile

1. Configure settings
2. Click **Save as Profile**
3. Enter a name

Example:

```text
TimeCrisis
PointBlank
VampireNight
```

### Activate a Profile

1. Select profile
2. Click **Activate Profile**

The dashboard automatically:

- Creates a backup
- Applies the profile
- Restarts `lightgun.service`

### Delete a Profile

1. Select profile
2. Click **Delete Profile**
3. Confirm deletion

Profile deletion cannot be undone.

---

## 9. Restore a Backup

1. Open **Configuration**
2. Enable **Restore**
3. Click **Restore Backup**
4. Select the required backup

The dashboard automatically:

- Creates a safety backup
- Restores the selected configuration
- Restarts `lightgun.service`

Backup entries display:

- Filename
- Timestamp
- File size

---

## 10. Game Compatibility Guide

The dashboard includes a built-in compatibility guide for supported PlayStation lightgun titles.

To open:

1. Open **Configuration**
2. Click **Guide**

Information provided includes:

- Supported lightguns
- Gun compatibility
- Port mappings
- Region compatibility
- Player support
- Additional requirements
- Game-specific notes

Supported systems:

- PlayStation 1
- PlayStation 2

Games are filtered automatically by system.

---

## 11. Firmware Flashing

1. Open **Service Menu**
2. Locate **SindenPS Adapter Firmware**
3. Select a firmware image
4. Select the adapter port
5. Verify detected chipset information
6. Click **Flash Firmware**

The dashboard automatically detects:

- Serial chipset
- Upload baud rate
- Connected adapter aliases

Supported serial types include:

- CH340
- FTDI
- CP2102
- ATmega16U2

Firmware is loaded automatically from:

```text
/home/sinden/Firmware
```

### Notes

- Files containing `.with_bootloader.` are not supported
- Firmware logs can be viewed via **Show Logs**
- Adapter ports refresh automatically
- Multiple adapters are supported
- Upload baud rate selection is automatic

---

## 12. Connected Adapters

The Service Menu includes a Connected Adapters panel.

For each adapter the dashboard displays:

- Player number
- Alias
- Real device path
- Firmware type
- Serial chipset
- Upload baud rate

Example:

```text
Player 1
Alias       : /dev/ttyGCON45S_0
Device      : /dev/ttyUSB0
Serial Type : CH340
Baud        : 57600
Firmware    : KONAMI-PAL
```

Dual-adapter systems display adapters separately.

---

## 13. Dashboard Icon Set

The dashboard supports two icon styles:

- PAL
- USA

To change:

1. Open **Service Menu**
2. Locate **Icon Set**
3. Select PAL or USA

Changes are applied immediately.

---

## 14. System Temperature

The Service Menu displays the current CPU temperature.

Possible states:

- NORMAL
- WARM
- HOT

Example:

```text
System Temperature
62.4°C (NORMAL)
```

Status updates automatically every few seconds.

---

## 15. SindenPS Platform Updates

The dashboard automatically checks GitHub for newer SindenPS versions.

When an update is available:

- An update banner appears
- Current version is displayed
- Available version is displayed

To update:

1. Open **Service Menu**
2. Locate **SindenPS Platform**
3. Click **Update Now**

During updates:

- Controls become disabled
- Status changes to:

```text
Updating...
```

- Progress can be viewed using **Show Logs**

---

## 16. Fan Control Service

### Overview

SindenPS includes an optional PWM fan control service.

Supported platforms:

- Raspberry Pi 3
- Raspberry Pi 4

Not required:

- Raspberry Pi 5

Pi 5 uses native firmware-controlled cooling.

The dashboard automatically hides PWM controls on unsupported hardware.

---

### Installing the Fan Service

When supported hardware is detected, a Fan Service section appears automatically.

To install:

1. Open **Service Menu**
2. Click **Install Fan Service**
3. Wait for installation to complete

The service installed is:

```text
fan-controller.service
```

---

### Fan Service Controls

The service supports:

- Start
- Stop
- Restart
- Show Logs

Real-time service status is displayed directly on the dashboard.

Example:

```text
fan-controller.service
active
```

---

### Fan Curve Editor

To customise cooling behaviour:

1. Open **Service Menu**
2. Locate `fan-controller.service`
3. Click **Edit Fan Curve**

Configuration can be modified without editing files manually.

---

### Fan Curve Graph

The graph provides a visual representation of cooling behaviour.

Features:

- Live curve rendering
- Automatic redraw while editing
- Temperature-to-speed visualisation

Graph axes:

| Axis | Function |
|--------|--------|
| X Axis | CPU Temperature (°C) |
| Y Axis | Fan Speed (%) |

---

### Fan Curve Points

Each point consists of:

| Temperature | Fan Speed |
|------------|------------|
| CPU °C | PWM % |

Default configuration:

| Temperature | Fan Speed |
|------------|------------|
| 63°C | 65% |
| 65°C | 70% |
| 70°C | 75% |
| 75°C | 80% |
| 80°C | 90% |
| 85°C | 100% |

Temperature points must remain in ascending order.

The controller interpolates between points automatically.

---

### Adding Additional Points

1. Open Fan Curve Editor
2. Click **Add Point**
3. Enter:
   - Temperature
   - Fan Speed
4. Save configuration

Points can be removed using **Remove**.

---

### Minimum Spin

Defines the lowest permitted PWM value.

Default:

```text
63%
```

Benefits:

- Prevents stalling
- Prevents chatter
- Reduces low-speed noise

---

### Hysteresis Drop

Prevents rapid fan speed changes around thresholds.

Default:

```text
5°C
```

Example:

```text
Speed increase at 70°C
Speed reduction below 65°C
```

Benefits:

- Reduced noise
- Smoother behavior
- Longer fan lifespan

---

### Saving Changes

When finished:

1. Click **Save Fan Curve & Restart**

The dashboard automatically:

- Saves configuration
- Creates a backup
- Restarts `fan-controller.service`

No reboot is required.

---

### Recommended Pi 4 Cooling

Recommended cooler:

Waveshare Pi 4 PWM Fan Heatsink

Alternative:

Generic AliExpress PWM heatsink/fan assemblies compatible with Raspberry Pi 4.

---

### Fan Troubleshooting

#### Fan Service Not Visible

Verify the platform is:

```text
Pi3
Pi4
```

PWM fan controls are hidden on unsupported hardware.

#### Fan Not Responding

Verify:

```text
fan-controller.service
```

is running and review logs using:

```text
Show Logs
```

#### High Temperatures

Check:

- Fan wiring
- PWM connection
- Airflow
- Heatsink installation
- Power supply stability

For sustained Raspberry Pi 4 workloads, the official Raspberry Pi power supply is recommended.

---

## 17. Logs & Troubleshooting

Available log sources:

- Lightgun Log
- `lightgun.service`
- `lightgun-monitor.service`
- `fan-controller.service`
- Firmware Flash logs
- Platform Update logs

All logs update automatically while visible.

---

## 18. Reboot & Shutdown

From **Service Menu**:

### Reboot

```text
Reboot OS
```

Restarts the Raspberry Pi.

### Shutdown

```text
Shutdown OS
```

Safely powers off the system.

Confirmation prompts are displayed before execution.

---

## Dashboard Features

Current SindenPS Dashboard features:

- Automatic platform detection
- Automatic adapter detection
- Dynamic vendor themes
- Philips CD-i support
- Hyper Blaster support
- Sony Analog support
- Dual adapter support
- Profile management
- Configuration backups
- Firmware flashing
- Automatic baud-rate detection
- Live service logs
- Live driver logs
- Game Compatibility Guide
- Fan service installation
- Fan curve editor
- Platform updates
- Icon set switching
- System temperature monitoring
- Mobile pull-to-refresh
- Progressive Web App support
- Reboot and shutdown controls

---

✅ That's it. Your SindenPS system is now ready to use.