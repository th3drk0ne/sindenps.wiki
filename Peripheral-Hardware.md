---
# Peripheral Hardware

## 1. Existing Arduino Based PS1 and PS2 adapters
SindenPS is fully compatible with all existing Arduino based adapters as it is based around the original OG Console Guides hardware instructions

## 2. SindenPS PCB Based Adapters and Pi Hats

I have created some easily reproducible hats and adapters for G-Con2 and G-Con45

---
### SindenPS PS1 Adapter v3
<img width="459" height="464" alt="image" src="https://github.com/user-attachments/assets/fe65e779-2412-473e-aa7b-2c11f915c17f" />


[PCB Gerber](https://github.com/th3drk0ne/sindenps/blob/main/PCB/Gerber/Gerber_SindenPS-PS1-Adapter-v3_PCB_SindenPS-PS1-Adapter-v3-(PJ-242)_2026-09-05.zip)\
PCB Thickness: 1 mm

BOM:\
1 x Arduino Nano V3.0 Supermini\
<img width="320" height="384" alt="image" src="https://github.com/user-attachments/assets/365c04d9-125d-480d-bc4f-a3ffe65666b9" />

1 x PCB Audio Connector PJ-320A 4-pin DIP\
<img width="350" height="335" alt="image" src="https://github.com/user-attachments/assets/6a195137-f549-4964-aaf4-f92110fa6f08" />

1 x PS2 Male 90 degree Connector\
<img width="432" height="308" alt="image" src="https://github.com/th3drk0ne/sindenps/blob/main/PCB/Images/PS2-connector.png" />

1 x PCB Audio Connector PJ-242 4-pin 2.5mm TRRS SMD (optional, required if interfacing with the Konami Interface Board)\
<img width="400" height="290" alt="image" src="https://github.com/user-attachments/assets/18969a8d-6c2c-42d3-b484-1ba9a5564146" />



[3D Printable Case by RayneX](https://www.printables.com/model/1633436-sinden-ps1-adapter-shell-sindenps)\
<img width="320" height="240" alt="image" src="https://github.com/user-attachments/assets/577016a4-9af6-4e25-b958-ba70881e5e1e" />


[3D Printable Case - SindenPS V3 case with a relief Logo for MJF printing](https://www.printables.com/model/1869217-sindenps-v3-adapter)

<img width="209" height="270" alt="IMG_0567" src="https://github.com/user-attachments/assets/7761cd58-8d28-4c53-b521-6f6d407add66" />



---
### SindenPS PS2 Hat v2
<img width="545" height="464" alt="image" src="https://github.com/user-attachments/assets/c408ec94-70c2-43a4-84cb-cd60eac6a3cf" />

[PCB Gerber](https://github.com/th3drk0ne/sindenps/blob/main/PCB/Gerber/Gerber_Sinden-Pi-PS2-Hat-v2_Sinden-Pi-PS2-Hat-v2_2026-08-15.zip?raw=true)\
PCB Thickness: 1.6 mm

BOM:\
2 x Arduino Pro Micro 16Mhz 5V (Do not use USB C clones)\
<img width="276" height="277" alt="image" src="https://github.com/user-attachments/assets/4b9adc97-2b6e-4fe7-a659-b99280c23d17" />

1 x 40 Pin 2.54mm 2x20 GPIO Female Header (multiple height versions available adjust to your specific requirements)\
<img width="400" height="304" alt="image" src="https://github.com/user-attachments/assets/d42908a0-ca61-4c23-be2b-f917ab34b2e1" />

2 x PCB Audio Connector PJ-320A 4-pin DIP\
<img width="350" height="335" alt="image" src="https://github.com/user-attachments/assets/6a195137-f549-4964-aaf4-f92110fa6f08" />

---
### Sinden PS2 PiZero2W Hat
<img width="776" height="360" alt="image" src="https://github.com/user-attachments/assets/58916499-2afc-4992-aaf8-09e777999f38" />

[PCB Gerber](https://github.com/th3drk0ne/sindenps/blob/main/PCB/Gerber/Gerber_Sinden-PS2-PiZero2W-Hat_PCB_Sinden-PS2-PiZero2W-Hat_2026-08-15.zip?raw=true)\
PCB Thickness: 1.2 mm

BOM:\
1 x Arduino Pro Micro 16Mhz 5V (Do not use USB C clones)\
<img width="276" height="277" alt="image" src="https://github.com/user-attachments/assets/4b9adc97-2b6e-4fe7-a659-b99280c23d17" />

1 x 40 Pin 2.54mm 2x20 GPIO Female Header (multiple height versions available adjust to your specific requirements) \
<img width="400" height="304" alt="image" src="https://github.com/user-attachments/assets/d42908a0-ca61-4c23-be2b-f917ab34b2e1" />

1 x PCB Audio Connector PJ-320A 4-pin DIP\
<img width="350" height="335" alt="image" src="https://github.com/user-attachments/assets/6a195137-f549-4964-aaf4-f92110fa6f08" />

3 x 11mm M2.5 brass or nylon standoff with 4mm M2.5 screws\
<img width="225" height="225" alt="image" src="https://github.com/user-attachments/assets/a93039c4-a565-4f97-885f-cbf7e287c392" />

---
[PCB Ordering Guide](https://github.com/th3drk0ne/sindenps/wiki/Order-PCB)

---

### Konami Interface Board by Widge™

<img width="532" height="336" alt="image" src="https://github.com/user-attachments/assets/6b5f4d36-6d80-4aa9-a50f-fd5a7fbe9c64" />\

BOM:

The table below lists the required parts by component type rather than by a specific manufacturer or supplier part number.

| Part Type | Value / Description | Package / Mounting | Quantity | Board References |
|---|---|---:|---:|---|
| Resistor | 390 ohm | 0603 SMD | 1 | R10 |
| Resistor | 680 kohm | 0603 SMD | 1 | R1 |
| Resistor | 1 kohm | 0603 SMD | 8 | R2-R9 |
| Ceramic capacitor | 100 nF | 0805 SMD | 1 | C1 |
| Ceramic capacitor | 100 nF | 0603 SMD | 2 | C2, C3 |
| Polarised capacitor | 4.7 uF | Case B, 3528 SMD | 1 | C4 |
| Power indicator LED | Blue | 0603 SMD | 1 | PWR |
| Audio socket | PCB-mount audio socket PJ-242 | SMD | 4 | P1-P4 |
| Resettable fuse | 1206 PTC 125mA | 1206 SMD | 1 | F1 |
| RCA socket | PCB-mount RCA socket | Through-hole | 1 | RCA |
| Integrated circuit | Video sync separator | SOP-8 SMD | 1 | LM1881 |
| Schottky diode | Schottky diode 1N5817| SOD-323 SMD | 4 | D1-D4 |

> Choose parts with the listed value, package, mounting style and electrical function. Manufacturer and supplier part numbers can vary, but replacements must be electrically and physically compatible with the PCB footprint.

This board is quite small and professional manufacturing from a PCB manufacturer is recommended, for this we have supplied the Gerber, BOM and Pick and Place file for ordering form JLCPCB you will need to supply a custom BOM yourself if using another fabricator 


[PCB Gerber](https://github.com/th3drk0ne/sindenps/blob/main/PCB/Gerber/Konami_Interface_Board/Gerber_Konami-Interface-Board-REV1.3_2026-09-05.zip?raw=true)\
PCB Thickness: 1.6 mm

[PCB BOM](https://github.com/th3drk0ne/sindenps/blob/main/PCB/Gerber/Konami_Interface_Board/BOM_Konami-Interface-Board-REV1.3_2026-09-05.csv?raw=true)

[PCB Pick and Place](https://github.com/th3drk0ne/sindenps/blob/main/PCB/Gerber/Konami_Interface_Board/PickAndPlace_PCB_Konami-Interface-Board-REV1.3_2026-09-05.csv?raw=true)

[PCBA Bundle](https://github.com/th3drk0ne/sindenps/blob/main/PCB/Gerber/Konami_Interface_Board/Konami_Interface_Board.zip?raw=true)


<img width="532" height="350" alt="image" src="https://github.com/user-attachments/assets/bccb9ba5-29fc-4eaa-855f-ed59bcd3dd12" />

SindenPS V3 Adapter with Konami interface Board

<img width="363" height="216" alt="IMG_0568" src="https://github.com/user-attachments/assets/5c1ff719-0ace-4216-8710-a4dfffacaac4" />



[PCBA Ordering Guide](https://github.com/th3drk0ne/sindenps/wiki/Order-PCB#optional-pcb-assembly-pcba)