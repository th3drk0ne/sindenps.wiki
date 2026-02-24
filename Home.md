 
![SindenPS](https://github.com/th3drk0ne/sindenps/blob/main/Media/Images/0.png)
---
Lightgun Driver Platform for PlayStation 1 & 2  
Powered by Raspberry Pi • Dual‑Mode • Dashboard Controlled

---

## 🎯 Overview

SindenPS is a complete lightgun driver and management platform designed to bring the Sinden Lightgun to real PlayStation 1 & 2 hardware.  
Running entirely on a Raspberry Pi, SindenPS translates Sinden tracking data into authentic G-Con2 or G-Con45 signals using official Sinden Lightgun Drivers and dedicated Arduino hardware.

The system features automatic mode switching, a full web dashboard, service management, driver version control, and profile‑based configuration — all designed for Original hardware, cabinet builds, plug‑and‑play setups, and long‑term reliability.

---

## 🟦 Core Features

### **Dual‑Mode Operation**
SindenPS supports two output modes:

#### **1. G-Con2 Mode (Default)**
- Uses an **Arduino Pro Micro**  
- Emulates a native **G-Con2 USB device**  
- Automatically active when no G-Con45 device is detected  
- Ideal for the majority of PS2 lightgun titles  

#### **2. G-Con45 Mode (Auto‑Switching)**
- Uses an **Arduino Nano Supermini**  
- Emulates a **G-Con45**  
- Activated automatically when the Arduino Nano is detected on the USB bus  
- Automatically reverts to G-Con2 mode when removed  

Mode switching is handled seamlessly by the Monitoring Service.

---

## 🖥️ Dashboard

SindenPS includes a full web‑based dashboard for managing the entire system:

### **Lightgun Log**
- Real‑time view of driver events  
- Mode switching notifications  
- USB detection logs  
- Error and warning reporting  

### **Services Tab**
Manage the two core background services:
- **Lightgun Service**  
- **Lightgun-Monitor Service**

Each service includes:
- Start/stop controls  
- Live service‑specific logs  
- Status indicators  

**Raspberry Pi Power Controls**
- Reboot  
- Shutdown  

**Driver Version Channels**

Switch between:
- **Latest** (current stable)  
- **Previous** (fallback)  
- **Beta** (experimental)

Channel switching automatically restarts services and updates the active driver.

### **Configuration Tab**
**Mode‑Aware Configuration**
The dashboard detects the active mode and loads the correct configuration set:
- G-Con2 settings  
- G-Con45 settings  


Options include:
- Recoil Configuration
- Camera Resolution
- Serial Port Configuration
- Offscreen Reload Behaviour
- Button mapping  
- Lightgun Calibration and Offsets
- Separate Settings for Player 1 & 2 (Some settings like camera resolution are global)

**Profile Management**
- Save and load named configuration profiles
- Delete Existing profiles 
- Profiles are backed up during driver upgrades and can be restored 
- Includes **pre‑configured profiles**:
   - Default
   - High-Resolution
   - Recoil-Arcade-Light
   - Recoil-Arcade-Strong
   - Recoil-MachineGun
   - Recoil-Shotgun
   - Recoil-Soft 

---

## 🔌 Hardware Architecture

```
Sinden Lightgun
        ↓
Raspberry Pi (Sinden LightgunMono Driver)
        ↓
Mode Translator (G-Con2 or G-Con45)
        ↓
Arduino Output Device
        ↓
PlayStation 1 or 2
```

---

## 📁 Repository Structure

```
/driver
    arm32/
    aarch64/
    x86_64/

/Linux
    opt/
    home/
    etc/

```

---

## 🚀 Project Goals

- Simplify the process for building the driver translation device for real PlayStation 1 and 2 hardware
- Deliver the most accurate modern‑display lightgun experience on real PS1 and PS2 hardware  
- Provide a stable, user‑friendly platform with zero command‑line requirements  
- Support both G-Con2 and G-Con45 titles through seamless hardware detection  
- Offer a polished, user‑friendly dashboard for configuration and monitoring  

---

## 🤝 Contributions
Pull requests and feature suggestions are welcome.

---

## 💬 Support
For issues, feature requests, or discussions, please use the GitHub Issues page.

