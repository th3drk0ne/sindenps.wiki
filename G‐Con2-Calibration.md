# G-Con2 Calibration (PS2 via Arduino USB)

This document explains how to calibrate a **GunCon 2** when it is emulated or presented to a **PlayStation 2 as a USB GunCon 2 device via Arduino**.

⚠️ G-Con2 Calibration calibration on PS2 **does not behave like PS1 GunCon calibration**.  
It uses specific button combinations that are not shown on screen.

---

## When Calibration Screen Appears

When the PlayStation 2 detects the Arduino as a **G-Con 2 USB device**, the console will automatically display the **G-Con 2 calibration screen**.

At this point:
- You should see a **calibration target** but no tracking crosshair
- The gun is detected, but **not yet calibrated**

---

## Basic Input Test (Important)

Before calibrating:

1. **Press the trigger**
2. You should **hear a gunshot sound**

✅ This confirms:
- USB communication is working
- Trigger input is detected

If you do **not** hear a gunshot, calibration will not work.

---

## Enabling Crosshair on G-Con-2 Calibration Screen (PS2)

G-Con 2 calibration is **not automatic**.

To enable actual screen tracking:

1. **Hold D‑Pad DOWN**
2. While still holding down **press the trigger**
3. Release both.

This enables live tracking mode.
A crosshair should now be visible, and tracking.

⚠️ This is required for most G-Con2 games.

---

## If Your Gun Is Already Calibrated

If you see a tracking crosshair that is aligned with your gun sights

- Press either **side button** on the gun
- The system will **continue past calibration**

No further action is required.

---

## Performing Calibration (Sinden Lightgun Global Calibration)

if you see a tracking crosshair that is **not** aligned with your gun sights, calibration is required:

1. **Hold LEFT on the D‑Pad for 3 seconds** (until the crosshair freezes at/near the center of the screen.
2. Aim and shoot at the frozen crosshair

the crosshair should begin tracking again and be aligned with your gun sights. if not then repeat this process.

This process forces the gun's own global calibration mode.
you can monitor the output from the Sinden Lightgun Driver log on the dashboard

### What you should see:
- On the **dashboard / Lightgun log**, a message appears:
```Entering Calibration mode
G-Con2 Calibration:
Point the lightgun at the center of the calibration screen and press the trigger
The log will say calibration complete, you can now press the side button to continue.
```
 