# SindenPS  
Modern Lightgun Driver Platform for PlayStation 2  
Powered by Raspberry Pi • Dual‑Mode • Dashboard Controlled

---

## 🎯 Overview

SindenPS is a complete lightgun driver and management platform designed to bring the Sinden Lightgun to real PlayStation 2 hardware.  
Running entirely on a Raspberry Pi, SindenPS translates Sinden tracking data into authentic GunCon2 or GCon45 signals using dedicated Arduino hardware.

The system features automatic mode switching, a full web dashboard, service management, driver version control, and profile‑based configuration — all designed for cabinet builds, plug‑and‑play setups, and long‑term reliability.

---

## 🟦 Core Features

### **Dual‑Mode Operation**
SindenPS supports two output modes:

#### **1. GunCon2 Mode (Default)**
- Uses an **Arduino Pro Micro**  
- Emulates a native **GunCon2 USB device**  
- Automatically active when no GCon45 device is detected  
- Ideal for the majority of PS2 lightgun titles  

#### **2. GCon45 Mode (Auto‑Switching)**
- Uses an **Arduino Nano**  
- Emulates a **GCon45**  
- Activated automatically when the Nano is detected on the USB bus  
- Automatically reverts to GunCon2 mode when removed  

Mode switching is handled seamlessly by the Monitoring Service.

---

## 🖥️ Dashboard

SindenPS includes a full web‑based dashboard for managing the entire system:

### **Driver Activity Log**
- Real‑time view of driver events  
- Mode switching notifications  
- USB detection logs  
- Error and warning reporting  

### **Services Tab**
Manage the two core background services:
- **Lightgun Service**  
- **Monitoring Service**

Each service includes:
- Start/stop controls  
- Live service‑specific logs  
- Status indicators  

### **Raspberry Pi Power Controls**
- Reboot  
- Shutdown  

Perfect for cabinet installations.

### **Driver Version Channels**
Switch between:
- **Latest** (current stable)  
- **Previous** (fallback)  
- **Beta** (experimental)

Channel switching automatically restarts services and updates the active driver.

### **Mode‑Aware Configuration**
The dashboard detects the active mode and loads the correct configuration set:
- GunCon2 settings  
- GCon45 settings  

Options include:
- Coordinate scaling  
- Deadzones  
- Smoothing  
- Offscreen behaviour  
- Button mapping  
- Recoil tuning  
- Serial timing  

### **Profiles**
- Save and load named configuration profiles  
- Duplicate or delete profiles  
- Includes **pre‑configured recoil profiles**:
  - Soft  
  - Arcade  
  - Aggressive  
  - Silent  

---

## 🔌 Hardware Architecture

```
Sinden Lightgun
        ↓
Raspberry Pi (SindenPS Driver)
        ↓
Mode Translator (GunCon2 or GCon45)
        ↓
Arduino Output Device
        ↓
PlayStation 2
```

---

## 📁 Repository Structure

```
/driver
    guncon2/
    gcon45/
    common/

/dashboard
    ui/
    backend/
    services/

/arduino
    pro_micro_guncon2/
    nano_gcon45/

/docs
    overview.md
    driver_modes.md
    dashboard.md
    serial_protocol.md
    recoil_profiles.md
```

---

## 🚀 Project Goals

- Deliver the most accurate modern‑display lightgun experience on real PS2 hardware  
- Provide a stable, cabinet‑friendly platform with zero command‑line requirements  
- Support both GunCon2 and GCon45 titles through seamless hardware detection  
- Offer a polished, user‑friendly dashboard for configuration and monitoring  

---

## 📜 License
[Choose a license appropriate for your project]

---

## 🤝 Contributions
Pull requests and feature suggestions are welcome.

---

## 💬 Support
For issues, feature requests, or discussions, please use the GitHub Issues page.

