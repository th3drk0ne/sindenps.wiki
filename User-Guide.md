# SindenPS Dashboard
## Quick Start (New Users)

This section gets you up and running with the SindenPS Web Dashboard in just a few minutes.

### 1. Power On & Wait
- Power on your Raspberry Pi system running SindenPS
- Wait **1–2 minutes** for the lightgun services to start fully

### 2. Open the Dashboard
From a phone, tablet, or PC on the same network, open a browser and go to:
 
**<http://sindenps.local>**

(On some older Android devices you my need to use <http://sindenps.home>

### 3. Check Status (Top Bar)
At the top of the page you’ll see:
- **Logo + Mode Icon**
  - PS1 mode = <img src="https://github.com/th3drk0ne/sindenps/blob/main/Linux/opt/lightgun-dashboard/ps1.png" width=10% height=10% align="bottom"> 
  - PS2 mode = <img src="https://github.com/th3drk0ne/sindenps/blob/main/Linux/opt/lightgun-dashboard/ps2.png" width=10% height=10% align="bottom">
  - Service starting / Mode not detected = <img src="https://github.com/th3drk0ne/sindenps/blob/main/Linux/opt/lightgun-dashboard/load.png" width=10% height=10% align="bottom"> 
  - lightgun service not running = <img src="https://github.com/th3drk0ne/sindenps/blob/main/Linux/opt/lightgun-dashboard/offline.png" width=10% height=10% align="bottom"> 

If the icon shows <img src="https://github.com/th3drk0ne/sindenps/blob/main/Linux/opt/lightgun-dashboard/offline.png" width=8% height=8% align="bottom">, go to the **Services** tab and start the service.

---

### 4. Start the Lightgun Service
1. Open the **Services** tab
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
- **Services tab → Show Logs**: systemd service logs
- **Driver Update → Show Logs**: update script output

Logs update automatically while visible.

---

### 10. Update the Platform (SindenPS Platform)

1. Go to **Services → SindenPS Platform**
2. Click **Check**
3. If an update is available, click **Update**

The system will:
- Download and install updates
- Restart the dashboard automatically

**Status:**
- `Updating…` → update in progress  
- `Up to date` → system is current  
- `Update available (x → y)` → newer version available  

> ⚠️ The dashboard will briefly disconnect during restart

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

### 12. Flash G-Con45 Firmware

1. Go to **Services → SindenPS G-Con45 Adapter Firmware**
2. Select:
   - Firmware file from prepopulated drop down menu 
   - Port (ttyGCON45S_0[Player 1] or ttyGCON45S_1[Player 2])
3. Click **Flash Firmware**

**Tips:**
- Ensure the adapter is connected before loading the page  
- If no ports appear, reconnect the device or reload the page
- Additional precompiled hex files can be copied to /home/sinden/Firmware 

> ⚠️ The lightgun.service will be stopped during the flashing process

---

### 13. View Logs (Troubleshooting)

- **Lightgun Log tab** – live driver output  
- **Services → Show Logs** – systemd service logs  
- **Driver Update → Show Logs**  
- **Platform Update → Show Logs**  
- **Firmware Flash → Show Logs**

Logs update automatically while visible.

---

### 14. Reboot / Shutdown

From the **Services** tab:
- **Reboot OS** – restarts the system  
- **Shutdown OS** – powers off safely  

You’ll be asked to confirm before shutdown.

---

✅ That’s it — your SindenPS system is ready to use.