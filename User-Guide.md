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

### 16. Dashboard Icon Set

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
### 17. Logs & Troubleshooting

Available logs:

- Lightgun Log
- lightgun.service logs
- lightgun-monitor.service logs
- Driver Update logs
- Firmware Flash logs
- Platform Update logs

All logs update automatically while visible.

---

### 18. System Temperature

The Service Menu tab displays current Raspberry Pi CPU temperature.

Temperature states:

- Normal
- Warm
- Hot

This updates automatically every few seconds.


✅ That’s it — your SindenPS system is ready to use.