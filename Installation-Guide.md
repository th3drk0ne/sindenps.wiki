![SindenPS](https://github.com/th3drk0ne/sindenps/blob/main/Media/Images/0.png)
---
# Step 1: Base OS Installation
## Install the latest Raspberry Pi Imager
### [Raspberry Pi Imager](https://www.raspberrypi.com/software/)

### Device: Select target hardware
![alt](https://github.com/th3drk0ne/sindenps/blob/main/Media/Images/1.jpg)
### OS: Select Raspberry PI OS (other)
![alt](https://github.com/th3drk0ne/sindenps/blob/main/Media/Images/2.jpg)
### OS: Select Raspberry Pi OS Lite (32-bit)
![alt](https://github.com/th3drk0ne/sindenps/blob/main/Media/Images/3.jpg)
### Storage: select your attached SD card
![alt](https://github.com/th3drk0ne/sindenps/blob/main/Media/Images/4.png)
### Configuration: set hostname to sindenps
![alt](https://github.com/th3drk0ne/sindenps/blob/main/Media/Images/5.png)
### Customisation: Set locale to match your region
![alt](https://github.com/th3drk0ne/sindenps/blob/main/Media/Images/6.jpg)
### Customisation: set username and password to sinden (password can be changed later)
![alt](https://github.com/th3drk0ne/sindenps/blob/main/Media/Images/7.png)
### Customisation: set the SSID and password of your WiFi. Required to connect via ssh
![alt](https://github.com/th3drk0ne/sindenps/blob/main/Media/Images/8.png)
### Customisation: SSH Authentication, must be enabled
![alt](https://github.com/th3drk0ne/sindenps/blob/main/Media/Images/9.png)

The rest of the Wizard is default so click next to complete the setup\
Insert into your Raspberry pi and give it 5-10 minutes to configure\
If the settings above are set correctly and you have the correct WiFi details you will be able to connect via
SSH using putty\
<br>
Hostname: sindenps.local\
Username: sinden\
Password: sinden

---

# Step 2: SindenPS Installation
## Connect to Raspberry Pi over SSH
### Using your SSH client of choice [Putty in this example]
![alt](https://github.com/th3drk0ne/sindenps/blob/main/Media/Images/10.png)
### Use The default credentials above
![alt](https://github.com/th3drk0ne/sindenps/blob/main/Media/Images/11.png)
### Install SindenPS with the latest official Sinden driver
```bash
sudo bash -c "$(wget -qO- "https://raw.githubusercontent.com/th3drk0ne/sindenps/master/setup.sh")"
```
### Reboot to complete the installation and configuration of the serial ports used by the PS2 Arduinos
![alt](https://github.com/th3drk0ne/sindenps/blob/main/Media/Images/12.png)

When successfully deployed you will be able to access the management page here\
**<http://sindenps.local>** 

On some environments you my need to use http://sindenps.home/, http://sindenps.home.arpa/ or worst case access using the IP Address of your SindenPS device

This is due to how some routers forward mDNS resolved names on your specific network


<img width="1575" height="899" alt="Screenshot from 2026-09-21 12-36-40" src="https://github.com/user-attachments/assets/7649832e-b04c-4eb9-8053-51438f06aa9a" />

