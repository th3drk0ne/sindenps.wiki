# SindenPS Dashboard
## Quick Start (New Users)

This section gets you up and running with the SindenPS Web Dashboard in just a few minutes.

### 1. Power On & Wait
- Power on your Raspberry Pi system running SindenPS
- Wait **1–2 minutes** for the lightgun services to start fully

### 2. Open the Dashboard
From a phone, tablet, or PC on the same network, open a browser and go to:
 
**<http://sindenps.local>**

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

### 10. Update the Driver (Optional)
1. Go to **Services → Driver Update**
2. Choose a channel:
   - `latest` (recommended)
   - `previous`, `beta`, `psiloc`, `ubuntu`
3. Click **Check**
4. Click **Update Now**

The system will update and restart services automatically.

---

### 11. Reboot / Shutdown
From the **Services** tab:
- **Reboot OS** – restarts the system
- **Shutdown OS** – powers off safely

You’ll be asked to confirm before shutdown.

✅ That’s it — your SindenPS system is ready to use.
---
# G-Con2 and G-Con45 Hardware

## 1. Existing Arduino Based PS1 and PS2 adapters
SindenPS is fully compatible with all existing Arduino based adapters as it is based around the original OG Console Guides hardware instructions

## 2. SindenPS PCB Based Adapters and PI Hats

I have created some easily reproducible hats and adapters for G-Con2 and G-Con45

---
### SindenPS PS1 Adapter v2
![SindenPS-PS1V2](https://github.com/th3drk0ne/sindenps/blob/main/PCB/Images/SindenPS-PS1V2.png)

[PCB Gerber](https://github.com/th3drk0ne/sindenps/blob/main/PCB/Gerber/Gerber_Sinden-PS1-Adapter-v2-Rev-1.1_PCB_Sinden-PS1-Adapter-v2-Rev-1.1_2026-02-21.zip?raw=true)\
PCB Thickness: 1 mm

BOM:\
Arduino Nano V3.0 Supermini\
<img width="320" height="384" alt="image" src="https://github.com/user-attachments/assets/365c04d9-125d-480d-bc4f-a3ffe65666b9" />

PCB Audio Connector PJ-320A 4-pin DIP\
<img width="350" height="335" alt="image" src="https://github.com/user-attachments/assets/6a195137-f549-4964-aaf4-f92110fa6f08" />

PS2 Male 90 degree Connector\
<img width="432" height="308" alt="image" src="https://github.com/th3drk0ne/sindenps/blob/main/PCB/Images/PS2-connector.png" />


---
### SindenPS PS2 Hat v2
![SindenPS-PS2HatV2](https://github.com/th3drk0ne/sindenps/blob/main/PCB/Images/SindenPS-PS2HatV2.png)

[PCB Gerber](https://github.com/th3drk0ne/sindenps/blob/main/PCB/Gerber/Gerber_Sinden-Pi-PS2-Hat-v2_Sinden-Pi-PS2-Hat-v2_2026-02-21.zip?raw=true)\
PCB Thickness: 1.6 mm

BOM:\
Arduino Pro Micro 16Mhz 5V (Do not use USB C clones)\
<img width="276" height="277" alt="image" src="https://github.com/user-attachments/assets/4b9adc97-2b6e-4fe7-a659-b99280c23d17" />

40 Pin 2.54mm 2x20 GPIO Female Header\
<img width="400" height="304" alt="image" src="https://github.com/user-attachments/assets/d42908a0-ca61-4c23-be2b-f917ab34b2e1" />

PCB Audio Connector PJ-320A 4-pin DIP\
<img width="350" height="335" alt="image" src="https://github.com/user-attachments/assets/6a195137-f549-4964-aaf4-f92110fa6f08" />

---
### Sinden PS2 PiZero2W Hat
![SindenPS-PS2HatPiZero2W](https://github.com/th3drk0ne/sindenps/blob/main/PCB/Images/SindenPS-PS2HatPiZero2W.png)

[PCB Gerber](https://github.com/th3drk0ne/sindenps/blob/main/PCB/Gerber/Gerber_Sinden-PS2-PiZero2W-Hat_PCB_Sinden-PS2-PiZero2W-Hat_2026-02-21.zip?raw=true)\
PCB Thickness: 1.2 mm

BOM:\
Arduino Pro Micro 16Mhz 5V (Do not use USB C clones)\
<img width="276" height="277" alt="image" src="https://github.com/user-attachments/assets/4b9adc97-2b6e-4fe7-a659-b99280c23d17" />

40 Pin 2.54mm 2x20 GPIO Female Header\
<img width="400" height="304" alt="image" src="https://github.com/user-attachments/assets/d42908a0-ca61-4c23-be2b-f917ab34b2e1" />

PCB Audio Connector PJ-320A 4-pin DIP\
<img width="350" height="335" alt="image" src="https://github.com/user-attachments/assets/6a195137-f549-4964-aaf4-f92110fa6f08" />

---
[PCB Ordering Guide](https://github.com/th3drk0ne/sindenps/wiki/Order-PCB)
