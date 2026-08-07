# SindenPS Dashboard
## Quick Start (New Users)

This section gets you up and running with the SindenPS Web Dashboard in just a few minutes.

### 1. Power On & Wait
- Power on your Raspberry Pi system running SindenPS
- Wait **1–2 minutes** for the lightgun services to start fully

### 2. Open the Dashboard
From a phone, tablet, or PC on the same network, open a browser and go to:
 
**<http://sindenps.local>**

On some environments you my need to use <http://sindenps.home>, <http://sindenps.home.arpa> or worst case access using the IP Address of your SindenPS device

This is due to how some routers forward mDNS resolved names on your specific network

---

### 3. Check Dashboard Status

At the top of the page you'll see:

- SindenPS logo
- Current platform indicator
- Region indicator (PAL / NTSC / Analog / DHT)
- Dual adapter indicators when two adapters are connected
- Real-time status updates

Status indicators:

| Indicator | Meaning |
|------------|------------|
| G-con45/Guncon | PlayStation 1 mode detected |
| G-con2/Guncon2 | PlayStation 2 mode detected |
| Loading | Adapter detection/configuration in progress |
| Offline/Game Over | lightgun.service not running | go to the **Service Menu** tab and start the service.

The dashboard colour theme changes automatically:

- Red = Namco G-Con45/Guncon
- Blue = Namco G-con2/Guncon2
- Yellow = Konami Hyper Blaster/Justifier
- Green = Sony Analog

---

### 4. Start the Lightgun Service
1. Open the **Service Menu** tab
2. Find `lightgun.service`
3. Click **Start**
4. Wait a few seconds until the status shows `active`

(Optional: start `lightgun-monitor.service` as well)

---

### 5. Verify Platform (G-Con2 / G-Con45)
- The platform is detected automatically
- The active mode is shown by:
  - The **icon** next to the logo
  - The **theme colour** of the UI
- No manual selection is required

---

### 6. Edit Configuration
1. Open the **Configuration** tab
2. Player 1 and Player 2 settings are shown separately
3. Settings are grouped by category (Camera, Buttons, Recoil, etc.)
4. Comments from the original config are shown under each setting

When finished:
- Click **Save & Restart**
- The system automatically:
  - Creates a backup
  - Saves changes safely
  - Restarts the lightgun service

---

### 7. Use Profiles (Recommended)
Profiles let you quickly switch between setups.

**Save a profile**
1. Configure settings
2. Click **Save as Profile**
3. Enter a name (e.g. `TimeCrisis`, `PointBlank`)

**Activate a profile**
1. Select a profile from the dropdown
2. Click **Activate Profile**
3. The system backs up the current config and restarts automatically

**Delete a profile**
1. Select the profile
2. Click Delete Profile
3. Confirm removal

Profile deletion cannot be undone.

**Restore a profile**
The restore system displays:

- Timestamp
- Backup file name
- Backup size

Selecting Restore automatically:

1. Restores the configuration
2. Creates a safety backup
3. Restarts lightgun.service

---

### 8. Restore a Backup (If Something Goes Wrong)
1. Go to **Configuration**
2. Enable **Restore**
3. Click **Restore Backup**
4. Select a backup from the list

A safety backup of the current file is always created before restoring.

---

### 9. View Logs (Troubleshooting)
- **Lightgun Log tab**: live driver output
- **Service Menu tab → Show Logs**: systemd service logs
- **Driver Update → Show Logs**: update script output

Logs update automatically while visible.

---

### 10. SindenPS Platform Updates

The dashboard automatically checks GitHub for newer SindenPS releases.

If a newer version exists:

- An update banner appears at the top of the page
- Current and available versions are displayed

Updating:

1. Open Services
2. Locate SindenPS Platform
3. Click Update Now

During updates:

- Buttons become disabled
- Status changes to Updating...
- Progress can be viewed using Show Logs

Once complete the dashboard returns to normal operation.

---

### 11. Update the Driver (Optional)

1. Go to **Services → Driver Update**
2. Choose a channel:
   - `latest` (recommended)
   - `previous`
   - `beta`
3. Click **Check**
4. Click **Update Now**

The system will update and restart services automatically.

---

### 12. Flash Adapter Firmware

1. Open Services
2. Locate SindenPS Adapter Firmware
3. Select a firmware image
4. Select adapter port
5. Select baud rate:

   - 57600 - Arduino Nano/Uno Clone based controllers with old bootloader
   - 115200 - Official UNO Controller with new bootloader

6. Click Flash Firmware

Supported firmware files are loaded automatically from:

/home/sinden/Firmware

Notes:

- Files containing ".with_bootloader." are not supported
- Firmware logs can be viewed using Show Logs
- Adapter ports refresh automatically
- Multiple adapters are supported

---

### 13. Connected Adapters

The Service Menu tab includes a Connected Adapters panel.

For each adapter the dashboard shows:

- Player number
- Alias
- Device path
- Firmware type (PS1 mode)

When two adapters are connected they are displayed separately.

--

### 14. View Logs (Troubleshooting)

- **Lightgun Log tab** – live driver output  
- **Services → Show Logs** – systemd service logs  
- **Driver Update → Show Logs**  
- **Platform Update → Show Logs**  
- **Firmware Flash → Show Logs**

Logs update automatically while visible.

---

### 15. Reboot / Shutdown

From the **Service Menu** tab:
- **Reboot OS** – restarts the system  
- **Shutdown OS** – powers off safely  

You’ll be asked to confirm before shutdown.

---

### 16. Icon Set

You can change which icon style is used throughout the dashboard.

Options:

- PAL
- USA

To change:

1. Open Services
2. Locate Dashboard Icon Set
3. Select PAL or USA

Changes apply immediately.

---

### 17. System Temperature

The Service Menu displays the current Raspberry Pi CPU temperature.

Temperature states:

- Normal
- Warm
- Hot

The temperature display updates automatically every few seconds.

Example:

```text
System Temperature
62.4°C (Normal)
```
---

### 18. Fan Control Service

#### Overview

SindenPS includes an optional PWM Fan Control Service for supported Raspberry Pi hardware.

The service monitors CPU temperature and automatically adjusts fan speed using a configurable fan curve.

Supported hardware:

- Raspberry Pi 3
- Raspberry Pi 4

Raspberry Pi 5 systems use native firmware-controlled fan support and do not require the SindenPS PWM fan service.

Recommended Fan for Pi 4B:

<img width="160" height="160" alt="image" src="https://github.com/user-attachments/assets/67dbe0f9-ed56-4bc1-8e9a-ea49801952ef" />

[Waveshare All-In-One Pi 4B Heatsink and Fan](https://www.waveshare.com/pi4-fan-pwm.htm)

[Generic AliExpress All-In-One Pi 4B Heatsink and Fan](https://www.aliexpress.com/item/1005005785195824.html?spm=a2g0o.productlist.main.10.57cfSDK2SDK2Fc&algo_pvid=b3d663fb-dc1b-4345-bdb5-853fb3edae08&algo_exp_id=b3d663fb-dc1b-4345-bdb5-853fb3edae08-9&pdp_ext_f=%7B%22order%22%3A%2268%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21EUR%2112.42%2111.92%21%21%2194.30%2190.53%21%400b15841617860970848414517e0dfc%2112000034347546230%21sea%21IE%210%21ABX%211%210%21n_tag%3A-29910%3Bd%3Ad0c91a42%3Bm03_new_user%3A-29895&curPageLogUid=dOpoaNMedSdV&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005005785195824%7C_p_origin_prod%3A)


Manual Wiring to GPIO Pins:\
<img width="315" height="134" alt="2026-08-07_10-01-19" src="https://github.com/user-attachments/assets/ea3d495b-3eca-46ca-afe2-3861458d438f" />


Using Header on PS2 HAT for Sinden v2 board (PWM wire connected to CTRL pin):\
<img width="335" height="110" alt="Image (7)" src="https://github.com/user-attachments/assets/1afdc978-b496-4e42-850d-ce215c7a3694" />


---

#### Installing the Fan Service

If your hardware supports PWM fan control, a Fan Service section will appear automatically within the Service Menu.

To install:

1. Open **Service Menu**
2. Select **Install Fan Service**
3. Wait for installation to complete
4. The installer will automatically be replaced with service controls

The following service is installed:

```text
fan-controller.service
```

---

#### Fan Service Controls

The dashboard provides standard service controls:

- Start
- Stop
- Restart
- Show Logs

The service status is displayed in real time.

Example:

```text
fan-controller.service
active
```

---

#### Fan Curve Editor

The Fan Curve Editor allows cooling behaviour to be customised directly from the dashboard.

To open:

1. Navigate to **Service Menu**
2. Locate **fan-controller.service**
3. Select **Edit Fan Curve**

The editor allows you to create custom cooling profiles without editing files manually.

---

#### Fan Curve Graph

The graph provides a visual representation of the cooling profile.

Features:

- Live curve rendering
- Automatic graph updates during editing
- Temperature-to-speed visualisation
- Current CPU temperature marker displayed on the graph

Graph axes:

| Axis | Function |
|--------|--------|
| X Axis | CPU Temperature (°C) |
| Y Axis | Fan Speed (%) |

This makes it easy to see exactly where the system is currently operating within the curve.

---

#### Fan Curve Points

Each point consists of:

| Temperature | Fan Speed |
|------------|------------|
| CPU °C | Fan PWM % |

Default configuration:

| Temperature | Fan Speed |
|------------|------------|
| 63°C | 65% |
| 65°C | 70% |
| 70°C | 75% |
| 75°C | 80% |
| 80°C | 90% |
| 85°C | 100% |

Temperatures must always be entered in ascending order.

The fan controller automatically interpolates between points to create smooth speed transitions.

---

#### Adding Additional Fan Curve Points

Additional stages can be created:

1. Open **Fan Curve Editor**
2. Select **Add Point**
3. Enter:
   - Temperature
   - Fan Speed
4. Save the configuration

Points can be removed using the **Remove** button.

---

#### Minimum Spin

Minimum Spin defines the lowest PWM value used when the fan is running.

Example:

```text
63%
```

This helps prevent:

- Fan stall conditions
- Fan chatter
- Low-speed motor noise

---

#### Hysteresis Drop

Hysteresis prevents fan speed oscillation when temperatures fluctuate around a threshold.

Default:

```text
5°C
```

Example:

- Fan increases speed at 70°C
- Speed is not reduced again until temperature falls below 65°C

Benefits:

- Reduced noise
- Smoother operation
- Extended fan lifespan

---

#### Saving Fan Curve Changes

When finished:

1. Select **Save Fan Curve & Restart**
2. Configuration is written to disk
3. `fan-controller.service` is automatically restarted
4. Updated settings are applied immediately

System reboot is not required.

---

#### Troubleshooting

##### Fan Service Not Visible

Verify that the detected system is:

```text
Pi3
Pi4
```

The service is automatically hidden on unsupported hardware.

##### Fan Not Responding

Check:

```text
fan-controller.service
```

is running and review logs using:

```text
Show Logs
```

##### High Temperatures

Check:

- Fan wiring
- PWM connection
- Airflow
- Heatsink installation
- Power supply stability

For Raspberry Pi 4 systems running prolonged CPU load, an official Raspberry Pi power supply is recommended.

---

### 19. Logs & Troubleshooting

Available logs:

- Lightgun Log
- lightgun.service logs
- lightgun-monitor.service logs
- fan-controller.service logs
- Driver Update logs
- Firmware Flash logs
- Platform Update logs

All logs update automatically while visible.

---

✅ That's it. Your SindenPS system is now ready to use.
